# Data Flow

This document traces the complete journey of a single user query — from the moment you press Enter to the moment the final answer appears on screen. Reading this will give you a deep understanding of how all the pieces work together.

---

## The Short Version

```
You type → CLI captures it → Agent starts → LLM decides what to do
→ Tools fetch data → LLM reads results → More tools if needed
→ LLM writes answer → CLI displays it
```

---

## High-Level Flow Diagram

```
User types a question and presses Enter
        │
        ▼
InputHistoryController
  - Saves the query to the up/down arrow history buffer
        │
        ▼
AgentRunnerController.run(query)
  - Creates an AbortController (so Escape key can cancel everything)
  - Loads or creates an InMemoryChatHistory for this session
  - Calls Agent.create() → then Agent.run(query)
        │
        ▼
Agent.run(query)  ← This is an AsyncGenerator; it streams events
  │
  ├─ Build system prompt (done ONCE at startup, not every iteration)
  │    ├─ buildSystemPrompt(model, soulContent)
  │    │    ├─ buildToolDescriptions(model)   // tells the LLM about each tool
  │    │    ├─ buildSkillsSection()           // lists available skills
  │    │    └─ soulContent (SOUL.md)         // Dexter's personality & philosophy
  │    └─ buildInitialPrompt(query, history) // adds recent conversation turns
  │
  └─ Iteration loop (runs up to 10 times)
       │
       ├─ callModel(currentPrompt)         ← ask the LLM what to do
       │    └─ callLlm() → LLM provider API (OpenAI, Anthropic, etc.)
       │         ├─ Anthropic: uses explicit cache_control on system prompt
       │         └─ Others: uses ChatPromptTemplate chain
       │
       ├─ yield ThinkingEvent  (if the LLM emits reasoning text first)
       │
       ├─ If the LLM says NO MORE TOOLS NEEDED:
       │    └─ yield DoneEvent  ←── FINAL ANSWER, loop ends
       │
       └─ If the LLM says CALL THESE TOOLS:
            │
            ├─ AgentToolExecutor.executeAll(response, ctx)
            │    ├─ Check: has this skill already run? (deduplicate)
            │    ├─ Check: does this tool need user approval? (write_file, edit_file)
            │    ├─ Check: has this tool been called too many times? (warn, don't block)
            │    ├─ Execute the tool (e.g., call the Financial Datasets API)
            │    ├─ Save result to scratchpad (the JSONL log file)
            │    └─ yield ToolStartEvent / ToolEndEvent / ToolErrorEvent
            │
            ├─ manageContextThreshold(ctx)
            │    └─ If estimated tokens > 100,000:
            │         Remove oldest tool results from memory (not from disk)
            │         yield ContextClearedEvent
            │
            └─ buildIterationPrompt(query, toolResults, usageStatus)
                 └─ go back to callModel() ← start next iteration

        │
        ▼
CLI receives events via async for loop
  - ToolStartEvent  → show spinner + tool name
  - ToolEndEvent    → show checkmark + one-line summary
  - ThinkingEvent   → show italic reasoning text
  - DoneEvent       → render full markdown answer
```

---

## System Prompt Construction (In Depth)

The system prompt is the set of instructions that tells the LLM who it is, what tools it has, and how to behave. It is built **once** when `Agent.create()` is called and reused for every iteration of the loop. It never changes mid-query.

Think of the system prompt as the briefing you give an employee before they start work. It tells them: "Here's who you are, here are the tools at your disposal, here's how to use them, and here are the rules."

```
buildSystemPrompt(model, soulContent)
│
├─ Static header
│    "You are Dexter, a CLI-based financial research assistant…"
│    "Today's date is Wednesday, March 4, 2026"
│
├─ ## Available Tools
│    └─ buildToolDescriptions(model)
│         For each registered tool, produces:
│         "### financial_search\n\n{multi-paragraph description}"
│         This tells the LLM WHEN to use each tool, WHEN NOT to,
│         and what format the results come back in.
│
├─ ## Tool Usage Policy
│    Static guidelines: don't call the same tool twice with same args,
│    stop when you have enough data, etc.
│
├─ ## Available Skills   (only if skills are present)
│    └─ buildSkillMetadataSection()
│         "- **dcf-valuation**: Performs discounted cash flow analysis…"
│         Lists skill names and descriptions so LLM knows they exist.
│
├─ ## Skill Usage Policy  (only if skills are present)
│    "Invoke relevant skills IMMEDIATELY as your first action…"
│
├─ ## Identity   (only if SOUL.md was loaded)
│    └─ Full text of SOUL.md
│         Dexter's personality, investing philosophy, what it values
│
└─ ## Response Format
     "Use markdown tables for comparisons. Bold key numbers. Etc."
```

**Anthropic prompt caching**: For Anthropic models (Claude), the entire system prompt is marked with `cache_control: { type: 'ephemeral' }`. Anthropic's API caches this on their servers, so the second and subsequent calls in the same session pay only for the new user messages — not the large system prompt. This typically saves ~90% on input token costs for the system prompt portion, which matters because the system prompt is 5–10k tokens and is resent on every iteration.

---

## Iteration Prompt Construction

After tool calls complete, Dexter builds a fresh prompt to send the LLM with all accumulated results. This is different from the system prompt — it changes every iteration.

```
buildIterationPrompt(query, toolResults, usageStatus)
│
├─ "Query: {the original user question}"
│
├─ "Data retrieved from tool calls:"
│    └─ scratchpad.getToolResults()
│         For each tool result still in context:
│           "### financial_search({ query: 'Apple revenue 2024' })"
│           "{ revenue: 391035000000, ... }"
│         For each cleared (removed) result:
│           "[Tool result #3 cleared from context]"
│           (The LLM knows data existed but was removed to save space)
│
├─ Tool usage status (only shown if a tool has been called ≥ 2 times)
│    "## Tool Usage This Query"
│    "- financial_search: 2/3 calls used"
│
└─ "Continue working on the query. When you have everything you need,
    write the final answer. Do not call more tools when ready."
```

---

## Tool Execution Detail

This is what happens for each individual tool call inside `AgentToolExecutor.executeAll()`:

```
For each tool_call in the LLM's response:
     │
     ├─ Step 1: Skill deduplication check
     │    Question: "Has this exact skill already run in this query?"
     │    If yes: silently skip — no event emitted, no error
     │    Why: Skills are long instructions; running them twice wastes tokens
     │
     ├─ Step 2: User approval gate (only for write_file and edit_file)
     │    Question: "Is this tool session-approved?"
     │    If not approved:
     │      yield ToolApprovalEvent → show the approval prompt in the UI
     │      Wait for user to press A (allow once), S (session), or D (deny)
     │      If 'allow-session': remember approval for all future queries this session
     │      If 'deny': yield ToolDeniedEvent → abort the entire run immediately
     │    Why: Dexter should never silently modify your files without permission
     │
     ├─ Step 3: Soft limit check
     │    Question: "Has this tool been called more than 3 times?"
     │    Or: "Is this query very similar to a previous query for this tool?"
     │    If yes: yield ToolLimitEvent (a warning) — execution still continues
     │    Why: Prevents infinite loops without hard-blocking the agent
     │
     ├─ Step 4: Execute
     │    yield ToolStartEvent { tool, args }
     │    result = await tool.invoke(args, { signal: abortSignal })
     │    duration = elapsed milliseconds
     │
     ├─ Step 5: Record
     │    scratchpad.addToolResult(toolName, args, result)
     │      → appends a JSONL line to .dexter/scratchpad/{file}.jsonl
     │    scratchpad.recordToolCall(toolName, queryArg)
     │      → increments call counter, stores query for similarity check
     │
     └─ Step 6: Emit
          yield ToolEndEvent { tool, args, result, duration }
          On error:
            yield ToolErrorEvent { tool, error: message }
            Error message is STILL saved to scratchpad so the LLM can
            reason about the failure and try a different approach
```

---

## Context Management: Keeping the LLM from Running Out of Memory

Every AI model has a "context window" — the maximum amount of text it can see at once. Dexter actively manages this to prevent hitting the limit.

### What Is a Context Window?

Imagine the LLM can only see a single printed page at a time. If too much data accumulates (from many tool calls), the page overflows. Dexter manages this by selectively removing old data from the page.

### Two Safety Mechanisms

| Mechanism | When It Triggers | What It Keeps | Where It's Handled |
|---|---|---|---|
| **Proactive clearing** | After every round of tool calls, when estimated size > 100,000 tokens | The 5 most recent tool results | `agent.ts → manageContextThreshold()` |
| **Reactive clearing** | When the LLM call fails with a context-overflow error | The 3 most recent tool results | `agent.ts` inner retry loop |

Both mechanisms call `scratchpad.clearOldestToolResults(keepCount)`, which marks old entries as "cleared" in memory. The actual JSONL file on disk is **never modified** — you can always inspect the full history later.

Cleared entries appear in the prompt as `[Tool result #N cleared from context]` — the LLM knows the data existed but was removed.

---

## Final Answer Generation

When the LLM produces a response with no tool calls — just text — the agent treats it as the final answer:

```typescript
// The DoneEvent contains everything about the completed run
DoneEvent {
  type: 'done',
  answer: string,              // The LLM's full answer text (markdown formatted)
  toolCalls: ToolCallRecord[], // Every tool that was called, in order
  iterations: number,          // How many LLM calls were made (1–10)
  totalTime: number,           // Total elapsed milliseconds
  tokenUsage?: {
    inputTokens: number,       // Tokens in all prompts combined
    outputTokens: number,      // Tokens in all LLM responses combined
    totalTokens: number,       // Sum of both
  },
  tokensPerSecond?: number,    // Speed metric (useful for comparing models)
}
```

The CLI renders `answer` as formatted markdown in the terminal, converting markdown tables to box-style tables, bold text to terminal bold, etc.

---

## Conversation History (Multi-Turn Sessions)

Dexter remembers what you asked earlier in the same session. This is handled by `InMemoryChatHistory`.

After each completed query:
- The user's question is stored as a `user` message
- The agent's answer is stored as an `assistant` message

On the **next** query, `buildHistoryContext` formats recent turns and prepends them to the prompt:

```
[Previous conversation context]
User: What is Apple's P/E ratio?
Assistant: Apple's current P/E ratio is 28.4×, compared to the S&P 500 average of ~21×...

[Current question]
How does that compare to Microsoft?
```

This is injected as the user prompt (not the system prompt) to avoid inflating the Anthropic cache prefix, which only caches the system prompt.
