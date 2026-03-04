# Data Flow

This document traces the complete journey of a user query from keyboard input to the final rendered answer.

---

## High-Level Flow

```
User types a question
        │
        ▼
InputHistoryController
  - Records input to up/down history
        │
        ▼
AgentRunnerController.run(query)
  - Creates AbortController (Escape to cancel)
  - Fetches/creates InMemoryChatHistory
  - Calls Agent.create() → Agent.run(query)
        │
        ▼
Agent.run(query)  ← AsyncGenerator<AgentEvent>
  │
  ├─ Build system prompt
  │    ├─ buildSystemPrompt(model, soulContent)
  │    │    ├─ buildToolDescriptions(model)   // rich per-tool guidance
  │    │    ├─ buildSkillsSection()           // available skill metadata
  │    │    └─ soulContent (SOUL.md)         // identity & philosophy
  │    └─ buildInitialPrompt(query, history) // prepend recent turns
  │
  └─ Iteration loop (max 10 iterations)
       │
       ├─ callModel(currentPrompt)
       │    └─ callLlm() → LLM provider API
       │         ├─ Anthropic: explicit messages + cache_control
       │         └─ Others: ChatPromptTemplate chain
       │
       ├─ yield ThinkingEvent  (if LLM emits reasoning text)
       │
       ├─ If no tool calls → yield DoneEvent  ←── FINAL ANSWER
       │
       └─ If tool calls:
            │
            ├─ AgentToolExecutor.executeAll(response, ctx)
            │    ├─ Check skill deduplication
            │    ├─ Check user approval (write_file, edit_file)
            │    ├─ Check soft limits (warn if > 3 calls)
            │    ├─ Execute tool
            │    ├─ scratchpad.addToolResult()
            │    └─ yield ToolStartEvent / ToolEndEvent / ToolErrorEvent
            │
            ├─ manageContextThreshold(ctx)
            │    └─ If estimated tokens > 100k:
            │         scratchpad.clearOldestToolResults(keep=5)
            │         yield ContextClearedEvent
            │
            └─ buildIterationPrompt(query, toolResults, usageStatus)
                 └─ go back to callModel()

        │
        ▼
CLI consumes events, re-renders terminal in real time
  - ToolStartEvent  → spinner + tool name
  - ToolEndEvent    → checkmark + summary
  - ThinkingEvent   → italic reasoning text
  - DoneEvent       → full markdown answer rendered
```

---

## System Prompt Construction

The system prompt is built once at agent creation and never changes within a query.

```
buildSystemPrompt(model, soulContent)
│
├─ Static header: "You are Dexter, a CLI assistant…"
├─ Current date: getCurrentDate()
├─ ## Available Tools
│    └─ buildToolDescriptions(model)
│         └─ For each RegisteredTool: "### {name}\n\n{richDescription}"
├─ ## Tool Usage Policy  (static guidance)
├─ ## Available Skills   (if skills exist)
│    └─ buildSkillMetadataSection()  → "- **dcf-valuation**: …"
├─ ## Skill Usage Policy (static guidance)
├─ ## Identity           (if SOUL.md loaded)
│    └─ full SOUL.md content
└─ ## Response Format    (table/formatting rules)
```

**Anthropic prompt caching**: For Anthropic models the entire system prompt is sent as a `SystemMessage` with `cache_control: { type: 'ephemeral' }`. This allows Anthropic to cache the prompt prefix and reduces input token costs by approximately 90% on repeat calls within the same session.

---

## Iteration Prompt Construction

After each set of tool calls the prompt is rebuilt with all accumulated results:

```
buildIterationPrompt(query, toolResults, usageStatus)
│
├─ "Query: {originalQuery}"
├─ "Data retrieved from tool calls:"
│    └─ scratchpad.getToolResults()
│         ├─ For each non-cleared tool_result entry:
│         │    "### {toolName}({args})\n{result}"
│         └─ For each cleared entry:
│              "[Tool result #N cleared from context]"
├─ Tool usage status (if any tool was called ≥ 2 times)
│    "## Tool Usage This Query\n- financial_search: 2/3 calls"
└─ "Continue working… do not call more tools when ready."
```

---

## Tool Execution Detail

```
AgentToolExecutor.executeAll(aiMessage, ctx)
│
└─ For each tool_call in aiMessage.tool_calls:
     │
     ├─ 1. Skill deduplication
     │       if toolName === 'skill' && scratchpad.hasExecutedSkill(skillName)
     │         → skip (emit nothing)
     │
     ├─ 2. User approval
     │       if toolName in { 'write_file', 'edit_file' }:
     │         if not session-approved:
     │           yield ToolApprovalEvent
     │           wait for requestToolApproval(tool, args)
     │           if 'deny' → yield ToolDeniedEvent → abort run
     │           if 'allow-session' → add to sessionApprovedTools
     │
     ├─ 3. Soft limit check
     │       scratchpad.canCallTool(toolName, queryArg)
     │       if warning → yield ToolLimitEvent (blocked: false)
     │
     ├─ 4. Execute
     │       yield ToolStartEvent
     │       result = await tool.invoke(args, { signal })
     │       duration = Date.now() - startTime
     │
     ├─ 5. Record
     │       scratchpad.addToolResult(toolName, args, result)
     │       scratchpad.recordToolCall(toolName, queryArg)
     │
     └─ 6. Emit
             yield ToolEndEvent (result, duration)
          on error:
             yield ToolErrorEvent
             scratchpad.addToolResult(toolName, args, errorMsg)
```

---

## Final Answer Generation

When the LLM produces a response with no tool calls (or with only text content), the agent treats it as the final answer and emits a `DoneEvent`:

```typescript
DoneEvent {
  type: 'done',
  answer: string,           // The LLM's full response text
  toolCalls: ToolCallRecord[], // All tool calls made during the run
  iterations: number,
  totalTime: number,        // milliseconds
  tokenUsage?: TokenUsage,  // input + output + total tokens
  tokensPerSecond?: number,
}
```

The CLI renders the `answer` field as formatted markdown in the terminal.

---

## Conversation History

Multi-turn memory is handled by `InMemoryChatHistory`:

- Each `DoneEvent.answer` is stored as an `assistant` message.
- The user's query is stored as a `user` message.
- On the next turn, `buildHistoryContext` prepends recent turns to the query:

```
[Previous conversation context]
User: {prev_user_message}
Assistant: {prev_assistant_message}
…

[Current question]
{current_query}
```

This is injected as the user prompt (not the system prompt) to avoid inflating the cached prefix.
