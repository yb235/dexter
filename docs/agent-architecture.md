# Agent Architecture

The agent is the core of Dexter. It is the "brain" — the component that receives your question, decides what tools to call, processes the results, and writes the final answer. This document explains exactly how it works, in detail.

---

## What Is an "Agent"?

An **agent** is an AI system that can use tools. Unlike a simple chat interface (where the AI reads your message and writes a reply), an agent can:

1. Look at your question
2. Decide it needs more information
3. Call a tool to get that information (e.g., fetch stock prices from an API)
4. Read the result and decide what to do next
5. Call more tools if necessary
6. Finally write a complete answer when it has enough data

This loop — think, act, observe, repeat — is what makes agents so powerful for research tasks. Dexter runs up to **10 iterations** of this loop per query.

---

## Agent Class (`src/agent/agent.ts`)

### Creating an Agent

```typescript
static async create(config: AgentConfig = {}): Promise<Agent>
```

`Agent.create()` is the **only** way to create an agent. You cannot call `new Agent()` directly. This is intentional — the creation process involves async operations (loading files, discovering tools) that would be awkward in a constructor.

Here is what `Agent.create()` does step by step:

1. **Calls `getTools(model)`** — assembles the list of tools available based on which API keys exist in the environment
2. **Calls `loadSoulDocument()`** — reads `SOUL.md` from `~/.dexter/SOUL.md` (your personal override) or the bundled copy in the repo
3. **Calls `buildSystemPrompt(model, soulContent)`** — constructs the full system prompt (see below)
4. **Constructs an `AgentToolExecutor`** — the component that actually runs tool calls

### Configuration Options

When you call `Agent.create()`, you can pass a configuration object:

```typescript
interface AgentConfig {
  model?: string;        // Which AI model to use. Default: 'gpt-5.2'
  modelProvider?: string;// Override the provider (usually auto-detected from model name)
  maxIterations?: number;// Maximum tool-call rounds. Default: 10
  signal?: AbortSignal;  // Wired to the Escape key — cancels everything when pressed

  // Called before write_file or edit_file executes
  requestToolApproval?: (request: {
    tool: string;
    args: Record<string, unknown>
  }) => Promise<ApprovalDecision>;

  // Tools that have been session-approved (persist across queries in a session)
  sessionApprovedTools?: Set<string>;
}
```

The `requestToolApproval` callback is how the agent asks the user "can I write this file?" before doing so. The CLI provides this callback; an eval run (headless) would not.

### The Run Loop

```typescript
async *run(query: string, inMemoryHistory?: InMemoryChatHistory): AsyncGenerator<AgentEvent>
```

This is the main entry point. It returns an **async generator** — a special type of function that yields values one at a time (like a stream). The CLI consumes these yielded values (called "events") and updates the terminal display in real time.

Key constants that control the loop:

```typescript
DEFAULT_MAX_ITERATIONS = 10   // Hard cap on LLM calls per query
MAX_OVERFLOW_RETRIES   = 2    // How many times to retry after a context overflow error
OVERFLOW_KEEP_TOOL_USES = 3   // When recovering from overflow, keep only 3 tool results
```

#### Loop Algorithm (Plain English)

```
Start with iteration = 0

Repeat (up to maxIterations times):
  iteration += 1

  Inner loop (handles context overflow retries):
    Try:
      Ask the LLM what to do next (callModel)
      Break out of inner loop on success

    If context overflow error AND we have retries left:
      Remove oldest tool results from memory (keep only 3)
      Tell the UI about the clearing (yield ContextClearedEvent)
      Rebuild the prompt with the reduced context
      Try again

    If context overflow AND no retries left:
      yield DoneEvent(error: "context too large")
      Stop

  Record token usage from this LLM call

  If LLM's response includes reasoning text (extended thinking):
    Save it to the scratchpad
    yield ThinkingEvent

  If LLM's response has NO tool calls:
    The LLM is done — it has the answer
    yield DoneEvent(answer text)
    Stop ← NORMAL EXIT

  Execute all tool calls from the LLM's response:
    For each tool call → yield events (start, end, error, approval, etc.)
    If the user denied a sensitive tool: yield DoneEvent(empty), stop

  Check context size (proactive clearing):
    If estimated tokens > 100,000:
      Clear oldest tool results (keep 5)

  Rebuild the prompt with all tool results accumulated so far
  Go back to top of loop

After max iterations: yield DoneEvent("Max iterations reached")
```

### Context Threshold Management

Two separate mechanisms handle context size:

| Mechanism | When Triggered | Results Kept | Location |
|---|---|---|---|
| **Proactive clearing** | After every tool round, when estimated tokens > 100k | 5 most recent | `agent.ts:manageContextThreshold` |
| **Reactive clearing** | When `callModel` throws a context-overflow error | 3 most recent | `agent.ts` inner retry loop |

Both call `scratchpad.clearOldestToolResults(keepCount)`, which marks old indices as cleared in memory. The actual JSONL file on disk is **never modified** — you can always inspect the full history.

---

## RunContext (`src/agent/run-context.ts`)

A `RunContext` is a simple container for all mutable state during one agent run. It is created fresh for each query.

```typescript
interface RunContext {
  readonly query: string;             // The original user question
  readonly scratchpad: Scratchpad;    // The JSONL log + context manager
  readonly tokenCounter: TokenCounter;// Accumulates token usage
  readonly startTime: number;         // Date.now() when the run started
  iteration: number;                  // Current iteration number (incremented each loop)
}
```

`createRunContext(query)` initialises all fields and constructs a fresh `Scratchpad` for the query. The scratchpad file is created at this point.

---

## Scratchpad (`src/agent/scratchpad.ts`)

The scratchpad is the **single source of truth** for everything the agent has done during a query. It serves three purposes at once:

1. **Debug log**: Every tool call is persisted to disk as a JSONL file. You can open this file after a run to see exactly what data the agent gathered.
2. **Context window manager**: The in-memory subset of results is what gets sent to the LLM. The scratchpad controls which results are included and which are cleared.
3. **Loop detection advisor**: It tracks call counts and query similarity to warn the LLM when it seems to be stuck in a loop.

### Where Are Scratchpad Files Stored?

```
.dexter/scratchpad/
├── 2026-03-04-150030_a1b2c3d4e5f6.jsonl
└── 2026-03-04-152211_b2c3d4e5f6a1.jsonl
```

File naming: `{YYYY-MM-DD-HHmmss}_{md5(query).slice(0,12)}.jsonl`

The timestamp tells you when the run started. The hash is derived from the query text, so you can identify which run corresponds to which question.

### JSONL Format

Each line in the file is a JSON object. "JSONL" means "JSON Lines" — one JSON object per line.

```typescript
interface ScratchpadEntry {
  type: 'init' | 'tool_result' | 'thinking';
  timestamp: string;                      // ISO 8601 — when this entry was written
  content?: string;                       // Used for 'init' (the query) and 'thinking'
  toolName?: string;                      // Used for 'tool_result' — which tool ran
  args?: Record<string, unknown>;         // The arguments passed to the tool
  result?: unknown;                       // The tool's response (parsed JSON or raw string)
}
```

**Example file:**
```jsonl
{"type":"init","content":"What is Apple's P/E ratio?","timestamp":"2026-03-04T15:00:30.000Z"}
{"type":"tool_result","toolName":"financial_search","args":{"query":"Apple P/E ratio"},"result":{"pe_ratio":28.4},"timestamp":"2026-03-04T15:00:32.415Z"}
{"type":"thinking","content":"The P/E is 28.4. Let me compare it to sector peers.","timestamp":"2026-03-04T15:00:34.001Z"}
```

### Context Clearing (In-Memory Only)

The JSONL file is **never modified after being written**. Clearing is done purely in-memory using a `Set<number>` of indices that should be excluded from the LLM's context:

```typescript
private clearedToolIndices: Set<number>  // e.g., {0, 1, 2} means first 3 tool results are cleared
```

`clearOldestToolResults(keepCount)` works like this:
1. Read all `tool_result` entries from the JSONL file
2. Calculate how many to clear: `totalResults - keepCount`
3. Add those oldest indices to `clearedToolIndices`
4. Return how many were cleared (so the agent can emit an event)

`getToolResults()` then renders cleared entries as: `[Tool result #N cleared from context]`

The LLM sees this placeholder and understands that data existed but was removed for space. It doesn't hallucinate the missing data — it knows it's gone.

### Soft Limits (Loop Detection)

Default config: `maxCallsPerTool = 3`, `similarityThreshold = 0.7`

`canCallTool(toolName, query?)` returns one of:
```typescript
{ allowed: true }                     // Normal — go ahead
{ allowed: true, warning: string }    // Over limit, or similar query detected
```

**Note**: The result is always `allowed: true`. Dexter never hard-blocks a tool call. The warning is passed to the UI (shown as a yellow ⚠ icon) and injected into the prompt so the LLM knows it may be repeating itself.

`recordToolCall(toolName, query?)` is called **after** each successful tool execution. It increments the per-tool counter and stores the query string for similarity comparison.

### Query Similarity Detection

When the same tool is called multiple times, Dexter checks whether the new query is too similar to a previous one. This is done using **Jaccard similarity** on the set of words in each query.

```
Words in query A: {"apple", "revenue", "annual"}
Words in query B: {"apple", "annual", "income"}

Intersection: {"apple", "annual"} → size = 2
Union: {"apple", "revenue", "annual", "income"} → size = 4

Jaccard similarity = 2/4 = 0.5

If similarity ≥ 0.7 (70% overlap), a warning is generated.
```

Only words longer than 2 characters are considered. All words are lowercased and punctuation is stripped before comparison.

### Tool Usage Display

`formatToolUsageForPrompt()` produces a summary table that is injected into the iteration prompt whenever any tool has been called at least once:

```
## Tool Usage This Query
- financial_search: 2/3 calls used
- web_search: 1/3 calls used
```

This helps the LLM understand how many more tool calls it has available before hitting the soft limit.

### Skill Deduplication

```typescript
hasExecutedSkill(skillName: string): boolean
```

This scans the JSONL file for any entry that looks like:
```json
{ "type": "tool_result", "toolName": "skill", "args": { "skill": "dcf-valuation" }, ... }
```

If found, `hasExecutedSkill("dcf-valuation")` returns `true`, and the tool executor skips the skill call. Each skill runs at most **once** per query — running it twice would just repeat the same instructions.

---

## AgentToolExecutor (`src/agent/tool-executor.ts`)

This class wraps tool dispatch with approval, limit checking, and event emission. It is the "switchboard" that routes tool calls from the LLM to the actual tool implementations.

```typescript
async *executeAll(response: AIMessage, ctx: RunContext): AsyncGenerator<ToolExecutionEvent>
```

For each `tool_call` in the LLM's `AIMessage`:

1. **Skill deduplication** — skip silently if the skill was already called
2. **Approval gate** — show approval prompt for `write_file` / `edit_file` if needed
3. **Soft limit check** — emit warning event if over the limit (never block)
4. **Execute** — `await tool.invoke(args, { signal })`
5. **Record** — save to scratchpad
6. **Emit** — `ToolStartEvent` → `ToolEndEvent` or `ToolErrorEvent`

Progress updates from nested tools (like `financial_search`, which internally runs its own mini-agent) are received via a `ProgressChannel` and forwarded as `ToolProgressEvent` to the CLI.

---

## TokenCounter (`src/agent/token-counter.ts`)

A simple accumulator that sums up token usage across all LLM calls during a run.

```typescript
class TokenCounter {
  add(usage?: TokenUsage): void                         // Add usage from one LLM call
  getUsage(): TokenUsage | undefined                    // Get accumulated total
  getTokensPerSecond(elapsedMs: number): number | undefined // Performance metric
}

interface TokenUsage {
  inputTokens: number;   // Tokens in the prompts you sent
  outputTokens: number;  // Tokens in the LLM's responses
  totalTokens: number;   // Sum of both
}
```

Token counts come directly from the LLM's response metadata — they are exact, not estimated. The accumulated total is included in the `DoneEvent` and shown in the debug panel.

---

## Agent Events

The agent communicates with the outside world exclusively through a stream of typed events. This is what allows the same agent code to work in the terminal UI, the eval runner, and any future interface.

All events are members of the `AgentEvent` discriminated union:

| Event Type | When It's Emitted | Key Fields |
|---|---|---|
| `thinking` | The LLM produces reasoning text before tool calls | `message: string` |
| `tool_start` | A tool begins executing | `tool: string`, `args: Record<string, unknown>` |
| `tool_end` | A tool completed successfully | `tool`, `args`, `result: string`, `duration: number` |
| `tool_error` | A tool threw an exception | `tool: string`, `error: string` |
| `tool_progress` | A nested tool sends a status update | `tool: string`, `message: string` |
| `tool_limit` | Soft limit warning emitted | `tool: string`, `warning: string`, `blocked: false` |
| `tool_approval` | User approved or denied a sensitive tool | `tool`, `args`, `approved: boolean` |
| `tool_denied` | User denied — run is aborting | `tool: string`, `args` |
| `context_cleared` | Oldest tool results pruned from context | `clearedCount: number`, `keptCount: number` |
| `done` | Final answer is ready | `answer`, `toolCalls`, `iterations`, `totalTime`, `tokenUsage` |

In the CLI, the main loop looks like this:

```typescript
for await (const event of agent.run(query)) {
  switch (event.type) {
    case 'tool_start':    showSpinner(event.tool); break;
    case 'tool_end':      showCheckmark(event.tool, summary); break;
    case 'thinking':      showItalicText(event.message); break;
    case 'done':          renderMarkdownAnswer(event.answer); break;
    // ...
  }
}
```

---

## Prompts (`src/agent/prompts.ts`)

### `loadSoulDocument()`

Looks for `SOUL.md` in this priority order:
1. `~/.dexter/SOUL.md` — your personal global override
2. `.dexter/SOUL.md` — project-level override
3. `../../SOUL.md` — bundled with the Dexter source code (the default)

Returns `null` if none are found — the system prompt simply omits the identity section.

### `buildSystemPrompt(model, soulContent)`

Assembles the complete system prompt. Called once per `Agent.create()`.

Sections in order:

| Section | Content | Included If |
|---|---|---|
| Role + date | "You are Dexter… Today is Wednesday, March 4, 2026" | Always |
| `## Available Tools` | Rich per-tool descriptions | Always |
| `## Tool Usage Policy` | Static behavioral guidelines | Always |
| `## Available Skills` | Skill names + descriptions | Skills exist |
| `## Skill Usage Policy` | Skill invocation guidelines | Skills exist |
| `## Identity` | Full `SOUL.md` content | SOUL.md was loaded |
| `## Response Format` | Table format, bold rules, etc. | Always |

### `buildIterationPrompt(query, toolResults, usageStatus?)`

The user-side prompt sent on every iteration after tool calls. Contains the original query, all (non-cleared) tool results, and optionally the tool usage status table.

### `getCurrentDate()`

Returns a human-readable date string like `"Wednesday, March 4, 2026"`. This is injected into every system prompt so the LLM knows the current date — essential for time-sensitive financial queries like "latest earnings" or "this quarter's revenue".
