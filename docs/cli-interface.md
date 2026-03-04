# CLI Interface

This document explains the terminal user interface that powers Dexter — how it's structured, what each component does, how keyboard input works, and how the display updates in real time as the agent works.

---

## What Is a Terminal UI?

Dexter's UI lives entirely in your terminal window (the command line). Unlike a traditional web app with HTML and CSS, the terminal UI is rendered using escape codes that tell the terminal emulator how to position text, apply colors, draw boxes, and show animations.

Dexter uses [`@mariozechner/pi-tui`](https://github.com/mariozechner/pi-tui) — a React-inspired framework for building terminal UIs. Instead of building DOM elements with React, pi-tui builds terminal layout nodes. The API (components, props, state) is intentionally similar to React, so if you've used React before, the concepts will feel familiar.

---

## Entry Point (`src/index.tsx`)

The very first thing that runs when you start Dexter:

```typescript
#!/usr/bin/env bun
import { config } from 'dotenv';
import { runCli } from './cli.js';

config({ quiet: true });  // Load .env file silently (no console output)
await runCli();           // Build and mount the terminal UI
```

Two things happen:
1. `.env` is loaded — all API keys and configuration values become available as `process.env.*`
2. `runCli()` is called — the terminal UI is built and starts accepting input

---

## CLI App (`src/cli.ts`)

The root of the application. Built on pi-tui:

- **`ProcessTerminal`** — wraps `process.stdout` and `process.stdin`, giving pi-tui control of the terminal
- **`TUI`** — the rendering engine (similar to React's `ReactDOM.render`)
- **`Container`, `Text`, `Spacer`** — layout primitives (similar to `<div>`, `<span>`, `<br>`)

### Application State Machine

The CLI is modelled as a state machine. At any moment, the application is in one of these modes:

| Mode | What You See | How to Enter |
|---|---|---|
| **Intro / Setup** | Welcome screen and API key entry prompts | First run, or when no API keys are configured |
| **Chat (idle)** | The input editor, waiting for a question | After setup, or after a query completes |
| **Chat (running)** | Spinner, tool call rows, streaming updates | After pressing Enter with a query |
| **Model selection** | Provider/model picker list | After typing `/model` |
| **Approval prompt** | "Allow / Allow Session / Deny" prompt for file writes | When Dexter wants to write or edit a file |

The application transitions between these modes based on user input and agent events.

### Tool Result Summarisation

Before displaying a `ToolEndEvent` in the chat log, `summarizeToolResult(tool, args, result)` condenses the raw data into a human-readable one-liner. Raw tool results can be thousands of characters of JSON — nobody wants to read that in the terminal.

```typescript
// Examples of what summarisation produces:
financial_search → "Called 3 data sources"
web_search       → "5 results"
browser          → "Captured page snapshot" (for snapshot action)
                   "Navigated to https://example.com" (for navigate)
read_file        → "Read file: path/to/file.txt"
skill            → "Loaded dcf-valuation skill"
(default)        → Truncated raw JSON, max 80 characters
```

---

## Controllers (`src/controllers/`)

Controllers are the "business logic" layer — they own state and orchestrate the interaction between the UI and the agent. They are separate from components (which are pure rendering).

### `AgentRunnerController` (`src/controllers/agent-runner.ts`)

This is the most important controller — it manages the entire lifecycle of agent runs in a session.

```typescript
class AgentRunnerController {
  async run(query: string): AsyncGenerator<AgentEvent>  // Start a new run
  abort(): void                                          // Cancel the running agent
}
```

What it manages:
- **One `Agent` instance** per session (created on first use, reused for subsequent queries)
- **`InMemoryChatHistory`** — stores the conversation so Dexter remembers context from previous questions in the same session
- **`AbortController`** — wired to the Escape key; calling `abort()` cancels the agent mid-execution
- **`requestToolApproval` callback** — provided to the agent so it can ask the user for permission before writing files
- **`sessionApprovedTools: Set<string>`** — tracks which tools you've already approved this session (so you're not asked again)

### `ModelSelectionController` (`src/controllers/model-selection.ts`)

Handles the `/model` command flow:

1. Reads the current model selection from `.dexter/settings.json`
2. Presents a two-step picker: first choose a provider, then choose a model
3. If the selected provider's API key is missing from `.env`, prompts you to enter it
4. Saves the new selection: `saveConfig({ provider, modelId })`

The validation step (checking for API key before saving) prevents you from selecting a model and then immediately getting an auth error on your next query.

### `InputHistoryController` (`src/controllers/input-history.ts`)

Implements the up/down arrow key recall of previous queries (like bash shell history):

- **Up arrow**: Navigate back to the previous query
- **Down arrow**: Navigate forward (or return to an empty input if you've gone past the most recent query)
- Stores queries in a circular buffer in memory — history is lost when you exit Dexter
- Called by the `CustomEditor` component on arrow key events

---

## Components (`src/components/`)

Components are pure rendering functions that accept props and return terminal layout nodes. They have no side effects — all state is managed by controllers and passed in as props.

### `ChatLogComponent` (`src/components/chat-log.ts`)

Renders the full conversation history — the main content area you see when using Dexter.

```
┌────────────────────────────────────────────────────────────────┐
│ > What is Apple's P/E ratio?                                   │  ← Your question
│                                                                │
│   🔍 financial_search(query="Apple P/E ratio")  ✓  2 sources  │  ← Tool call
│                                                                │
│   Apple's current P/E ratio is 28.4×, compared to the S&P 500 │  ← Final answer
│   average of ~21×. Apple trades at a premium due to its high  │
│   margins and strong brand moat.                               │
│                                                                │
│ > How does that compare to Microsoft?                          │  ← Second question
│   …                                                            │
└────────────────────────────────────────────────────────────────┘
```

Internally, the component works with `DisplayEvent` objects — a derived format that aggregates `tool_start` + `tool_end` (or `tool_error`) into a single display row with a completion state. This prevents flickering and ensures the UI always shows a consistent state.

### `WorkingIndicatorComponent` (`src/components/working-indicator.ts`)

The animated spinner shown while the agent is thinking (waiting for LLM responses):

```
⠸ Analysing…
```

Uses `thinkingVerbs` (from `src/utils/thinking-verbs.ts`) to randomly select a verb every few seconds:
- "Analysing…"
- "Researching…"
- "Crunching numbers…"
- "Thinking…"

This makes the wait feel less static and gives the UI a sense of activity even when waiting for API responses.

### `ApprovalPromptComponent` (`src/components/approval-prompt.ts`)

Rendered when Dexter wants to write or edit a file and needs your permission:

```
  Dexter wants to write a file:
  Path: /home/user/analysis.md

  [A] Allow once   [S] Allow for session   [D] Deny
```

- **`A` key**: Allow this one write operation. You'll be asked again next time.
- **`S` key**: Allow all file writes for the rest of this session. You won't be asked again.
- **`D` key**: Deny. The agent run **aborts immediately** — the LLM does not get a chance to try an alternative.

Returns an `ApprovalDecision` value back to the agent.

### `CustomEditor` (`src/components/custom-editor.ts`)

The multi-line text input field where you type your questions:

- **`Enter`**: Submit your question to the agent
- **`Shift+Enter`**: Insert a newline (for multi-line questions)
- **`↑` / `↓`**: Navigate through previous questions (via `InputHistoryController`)
- Syntax highlighting for the input area (makes URLs and code stand out)
- Supports paste from clipboard

### `DebugPanelComponent` (`src/components/debug-panel.ts`)

An optional debug overlay (hidden by default, shown with a specific flag):

```
Scratchpad: .dexter/scratchpad/2026-03-04-150030_a1b2c3d4e5f6.jsonl
Tokens: 1,234 in / 456 out / 1,690 total
Speed: 342 tokens/sec
Iteration: 3/10
```

Useful for developers monitoring performance, debugging unexpected behavior, or understanding why a query used many tokens.

### `IntroComponent` (`src/components/intro.ts`)

Shown on first launch or when no API keys are found:

- Welcome message explaining what Dexter is
- Step-by-step prompts for each required API key
- Validates that the entered keys work before proceeding

### `ToolEventComponent` (`src/components/tool-event.ts`)

Renders a single tool call row in the chat log:

```
 🔍 financial_search(query="Apple revenue 2024")  ✓  Called 1 data source  (1.2s)
```

Status icons and their meanings:
- `⋯` — Currently running (animated dots)
- `✓` — Completed successfully (green)
- `✗` — Failed with an error (red)
- `⚠` — Soft limit warning triggered (yellow) — tool ran but may be hitting limits

The duration (e.g., `1.2s`) is shown after completion, giving you a sense of how long each API call took.

### `AnswerBoxComponent` (`src/components/answer-box.ts`)

Renders the final answer with full markdown formatting:

- **Markdown tables** → converted to box-style terminal tables using `markdown-table.ts`
  ```
  ┌─────────────┬──────────┬──────────┐
  │ Metric      │ AAPL     │ MSFT     │
  ├─────────────┼──────────┼──────────┤
  │ P/E Ratio   │ 28.4×    │ 33.1×    │
  │ Gross Margin│ 46.2%    │ 69.4%    │
  └─────────────┴──────────┴──────────┘
  ```
- **`**bold text**`** → terminal bold (bright white)
- **Line wrapping** → respects the terminal width; long lines are wrapped cleanly
- **Code blocks** → monospace with subtle background

### `SelectListComponent` (`src/components/select-list.ts`)

A generic keyboard-navigable list selector used for:
- Provider selection in `/model`
- Model selection in `/model`

```
  Select a provider:
  > OpenAI
    Anthropic
    Google
    xAI
    ...
```

Arrow keys move the selection. Enter confirms.

### `UserQueryComponent` (`src/components/user-query.ts`)

Echoes your submitted question back in the chat log so you can see the full conversation context:

```
> What is Apple's P/E ratio?
```

---

## Theme (`src/theme.ts`)

All colors and text styles are centralised in the theme:

```typescript
export const theme = {
  primary:    '#7C3AED',  // Purple — used for headings and primary elements
  secondary:  '#6D28D9',  // Darker purple — used for secondary elements
  success:    '#10B981',  // Green — used for ✓ checkmarks and successful operations
  error:      '#EF4444',  // Red — used for ✗ errors and failures
  warning:    '#F59E0B',  // Amber — used for ⚠ limit warnings
  muted:      '#6B7280',  // Grey — used for metadata (durations, iteration counts)
  text:       '#F9FAFB',  // Near-white — the default text color
};
```

If you want to customise Dexter's appearance, `src/theme.ts` is the only file you need to change.

---

## Keyboard Shortcuts Reference

| Key | Context | Action |
|---|---|---|
| `Enter` | Input editor | Submit query to agent |
| `Shift+Enter` | Input editor | Insert newline |
| `Escape` | While agent is running | Cancel the agent (sends AbortSignal) |
| `↑` | Input editor (idle) | Navigate to previous query in history |
| `↓` | Input editor (browsing history) | Navigate forward in history |
| `A` | Approval prompt | Allow this file write once |
| `S` | Approval prompt | Allow all file writes this session |
| `D` | Approval prompt | Deny — abort the agent run |
| `Ctrl+C` | Anywhere | Exit Dexter |

---

## Slash Commands

Queries starting with `/` are intercepted by the CLI before reaching the agent:

| Command | What It Does |
|---|---|
| `/model` | Opens the two-step provider/model selector |
| `/clear` | Clears the chat log (does not affect conversation history) |

Any other input (without `/`) is forwarded to the agent as a research query.

---

## How Real-Time Updates Work

The terminal UI re-renders based on events streamed from the agent. Here's the exact mechanism:

1. **You press Enter** → query is sent to `AgentRunnerController.run(query)`
2. **Controller creates async generator** → `agent.run(query)` returns a stream of events
3. **Controller reads events in a loop** → `for await (const event of agent.run(query))`
4. **Each event updates React-like state** → `setEvents([...events, event])`
5. **pi-tui re-renders** → the diff between old and new state is applied to the terminal
6. **You see updates in real time** → tool call rows appear as they happen, spinner animates, final answer renders when complete

This architecture means the terminal updates at the granularity of individual agent events — you see each tool call appear individually, not all at once at the end.
