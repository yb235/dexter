# Agent Architecture

The agent is the heart of Dexter. This document covers the `Agent` class, the scratchpad, context management, the tool executor, token counting, and the complete event type system.

---

## Agent Class (`src/agent/agent.ts`)

### Construction

```typescript
static async create(config: AgentConfig = {}): Promise<Agent>
```

`Agent.create()` is the only way to instantiate an agent. It:
1. Calls `getTools(model)` to assemble the active tool list.
2. Calls `loadSoulDocument()` to read `SOUL.md` from `~/.dexter/SOUL.md` (user override) or the bundled copy.
3. Calls `buildSystemPrompt(model, soulContent)` once — the prompt does not change during a run.
4. Constructs an `AgentToolExecutor` with the tool map and approval callback.

### Configuration

```typescript
interface AgentConfig {
  model?: string;                    // default: 'gpt-5.2'
  modelProvider?: string;
  maxIterations?: number;            // default: 10
  signal?: AbortSignal;              // Escape key cancellation
  requestToolApproval?: (request: { tool: string; args: Record<string, unknown> })
    => Promise<ApprovalDecision>;    // called for write_file / edit_file
  sessionApprovedTools?: Set<string>;// persists across queries in the same session
}
```

### Run Loop

```typescript
async *run(query: string, inMemoryHistory?: InMemoryChatHistory): AsyncGenerator<AgentEvent>
```

Key constants:
- `DEFAULT_MAX_ITERATIONS = 10` — hard cap on LLM calls per query.
- `MAX_OVERFLOW_RETRIES = 2` — max attempts to recover from a context-overflow error.
- `OVERFLOW_KEEP_TOOL_USES = 3` — when recovering from overflow, keep only 3 tool results.

**Loop algorithm:**

```
while iteration < maxIterations:
  iteration++
  
  inner_loop:
    try:
      response, usage = callModel(currentPrompt)
      break inner_loop
    catch ContextOverflowError (and retries remaining):
      clearedCount = scratchpad.clearOldestToolResults(OVERFLOW_KEEP_TOOL_USES)
      if clearedCount > 0:
        yield ContextClearedEvent
        rebuild currentPrompt
        continue inner_loop
      else:
        yield DoneEvent(error)
        return

  tokenCounter.add(usage)

  if response has thinking text AND has tool calls:
    scratchpad.addThinking(text)
    yield ThinkingEvent

  if response has no tool calls:
    yield DoneEvent(responseText)  ← DONE
    return

  for event in toolExecutor.executeAll(response, ctx):
    yield event
    if event.type === 'tool_denied':
      yield DoneEvent(empty)
      return

  manageContextThreshold(ctx)   ← proactive clearing
  currentPrompt = buildIterationPrompt(...)

yield DoneEvent("Max iterations reached")
```

### Context Threshold Management

Two separate mechanisms handle context size:

| Mechanism | When triggered | Keeps | Source |
|---|---|---|---|
| Proactive clearing | After every tool round, estimated tokens > 100k | 5 most recent | `agent.ts:manageContextThreshold` |
| Reactive clearing | `callModel` throws a context-overflow error | 3 most recent | `agent.ts` inner retry loop |

Both call `scratchpad.clearOldestToolResults(keepCount)`, which marks indices in-memory without touching the JSONL file.

---

## RunContext (`src/agent/run-context.ts`)

Mutable state bundled together for a single agent run:

```typescript
interface RunContext {
  readonly query: string;
  readonly scratchpad: Scratchpad;
  readonly tokenCounter: TokenCounter;
  readonly startTime: number;   // Date.now() at run start
  iteration: number;            // incremented each loop
}
```

`createRunContext(query)` initialises all fields and constructs a fresh `Scratchpad` for the query.

---

## Scratchpad (`src/agent/scratchpad.ts`)

The scratchpad is the **single source of truth** for all work done during a query. It serves three purposes simultaneously:

1. **Debugging log**: persisted as `JSONL` under `.dexter/scratchpad/{timestamp}_{queryHash}.jsonl`.
2. **Context window**: `getToolResults()` formats the in-memory subset that gets sent to the LLM.
3. **Graceful exit advisor**: tracks call counts and query similarity to warn the LLM about retry loops.

### JSONL Format

Each line is a JSON object conforming to `ScratchpadEntry`:

```typescript
interface ScratchpadEntry {
  type: 'init' | 'tool_result' | 'thinking';
  timestamp: string;   // ISO 8601
  content?: string;    // for init / thinking
  toolName?: string;   // for tool_result
  args?: Record<string, unknown>;
  result?: unknown;    // parsed JSON object if valid JSON, otherwise raw string
}
```

Example JSONL file:
```jsonl
{"type":"init","content":"What is Apple's P/E ratio?","timestamp":"2026-01-21T15:30:45.000Z"}
{"type":"tool_result","toolName":"financial_search","args":{"query":"Apple P/E ratio"},"result":{"pe_ratio":28.4},"timestamp":"..."}
{"type":"thinking","content":"The P/E is 28.4. Let me compare to peers.","timestamp":"..."}
```

File naming: `{YYYY-MM-DD-HHmmss}_{md5(query).slice(0,12)}.jsonl`

### Context Clearing

The JSONL file is **never modified**. Clearing is purely in-memory:

```typescript
private clearedToolIndices: Set<number>
```

`clearOldestToolResults(keepCount)`:
1. Reads all entries from disk.
2. Collects indices of non-cleared `tool_result` entries.
3. Adds the oldest `(total - keepCount)` indices to `clearedToolIndices`.
4. Returns how many were cleared.

`getToolResults()` renders cleared entries as `[Tool result #N cleared from context]` placeholders, so the LLM knows data existed but was removed.

### Soft Limits

Default config: `maxCallsPerTool = 3`, `similarityThreshold = 0.7`.

`canCallTool(toolName, query?)` returns:

```typescript
{ allowed: true }                    // normal
{ allowed: true, warning: string }   // over limit or similar query
```

**Always `allowed: true`** — hard blocks are never issued.

`recordToolCall(toolName, query?)` is called after each successful execution to update counts and query history.

`formatToolUsageForPrompt()` formats a usage table injected into the iteration prompt when any tool has been called ≥ 1 time.

### Query Similarity Detection

Uses **Jaccard similarity** on word sets (words > 2 characters, lowercased, punctuation stripped):

```
similarity = |intersection| / |union|
```

If similarity ≥ 0.7 between the new query and any previous query for the same tool, a warning is returned.

### Skill Deduplication

```typescript
hasExecutedSkill(skillName: string): boolean
```

Scans entries for `type === 'tool_result' && toolName === 'skill' && args.skill === skillName`. Checked by `AgentToolExecutor` before invoking the skill tool.

---

## AgentToolExecutor (`src/agent/tool-executor.ts`)

Wraps tool dispatch with approval, limit checking, and event emission.

```typescript
async *executeAll(response: AIMessage, ctx: RunContext): AsyncGenerator<ToolExecutionEvent>
```

For each `tool_call` in the `AIMessage`:
1. **Skill deduplication** — skip if already executed.
2. **Approval gate** — prompt user for `write_file` / `edit_file` if not session-approved.
3. **Soft limit check** — warn (never block).
4. **Execute** — `await tool.invoke(args, { signal })`.
5. **Record** — `scratchpad.addToolResult` + `scratchpad.recordToolCall`.
6. **Emit** — `ToolStartEvent` → `ToolEndEvent` or `ToolErrorEvent`.

Progress updates from subagent tools (like `financial_search`) are forwarded as `ToolProgressEvent`.

---

## TokenCounter (`src/agent/token-counter.ts`)

Lightweight accumulator for token usage reported by the LLM provider:

```typescript
class TokenCounter {
  add(usage?: TokenUsage): void
  getUsage(): TokenUsage | undefined
  getTokensPerSecond(elapsedMs: number): number | undefined
}

interface TokenUsage {
  inputTokens: number;
  outputTokens: number;
  totalTokens: number;
}
```

Token counts come from the LLM response metadata (not estimated). The `DoneEvent` includes the accumulated total.

---

## Agent Events

All events are typed members of the discriminated union `AgentEvent`:

| Event type | When emitted | Key fields |
|---|---|---|
| `thinking` | LLM emits reasoning text before tool calls | `message: string` |
| `tool_start` | Tool begins executing | `tool`, `args` |
| `tool_end` | Tool succeeded | `tool`, `args`, `result`, `duration` |
| `tool_error` | Tool threw an exception | `tool`, `error` |
| `tool_progress` | Subagent sends progress update | `tool`, `message` |
| `tool_limit` | Soft limit warning | `tool`, `warning`, `blocked: false` |
| `tool_approval` | User approved / denied a sensitive tool | `tool`, `args`, `approved` |
| `tool_denied` | User denied — run aborts | `tool`, `args` |
| `context_cleared` | Oldest tool results pruned | `clearedCount`, `keptCount` |
| `done` | Final answer ready | `answer`, `toolCalls`, `iterations`, `totalTime`, `tokenUsage` |

The CLI consumes these via an `async for` loop and updates the terminal UI on each event.

---

## Prompts (`src/agent/prompts.ts`)

### `loadSoulDocument()`

Tries `~/.dexter/SOUL.md` first, falls back to `../../SOUL.md` (bundled). Returns `null` if neither exists — the identity section is simply omitted.

### `buildSystemPrompt(model, soulContent)`

Assembles the full system prompt. Called once per `Agent.create()`.

Sections (in order):
1. Role declaration + current date
2. `## Available Tools` — `buildToolDescriptions(model)`
3. `## Tool Usage Policy` — static guidelines
4. `## Available Skills` — `buildSkillMetadataSection()` (omitted if no skills)
5. `## Skill Usage Policy` — static guidelines (omitted if no skills)
6. `## Identity` — `soulContent` (omitted if null)
7. `## Response Format` — table format rules

### `buildIterationPrompt(query, toolResults, usageStatus?)`

The user-side prompt sent on every iteration after the first tool call. Contains:
- The original query
- All (non-cleared) tool results formatted as `### toolName(args)\n{result}`
- Tool usage status table (if any tools have been called)
- Instruction to write the final answer when ready

### `getCurrentDate()`

Returns a human-readable date string (e.g., `"Wednesday, January 21, 2026"`) injected into every system prompt. This ensures the LLM is aware of the current date for time-sensitive financial queries.
