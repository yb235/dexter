# CLI Interface

Dexter's terminal UI is built with [`@mariozechner/pi-tui`](https://github.com/mariozechner/pi-tui) — a React-inspired terminal UI framework (similar to Ink). The CLI is organised into **components** (pure rendering), **controllers** (business logic), and **hooks** (state management).

---

## Entry Point (`src/index.tsx`)

```typescript
#!/usr/bin/env bun
import { config } from 'dotenv';
import { runCli } from './cli.js';

config({ quiet: true });  // load .env file silently
await runCli();
```

`dotenv` loads `.env` before any other code runs. `runCli()` builds and mounts the terminal UI.

---

## CLI App (`src/cli.ts`)

Built on `@mariozechner/pi-tui`:
- `ProcessTerminal` — wraps `process.stdout` and `process.stdin`
- `TUI` — the root rendering engine (React-like reconciler for the terminal)
- `Container`, `Text`, `Spacer` — layout primitives

The root component manages application state as a state machine with the following modes:

| Mode | Description |
|---|---|
| Intro / setup | API key entry, welcome screen |
| Chat (idle) | User typing a query |
| Chat (running) | Agent executing, streaming events to UI |
| Model selection | Provider/model picker |
| Approval prompt | User consent for sensitive tool operations |

### Tool result summarisation

Before displaying a `ToolEndEvent`, `summarizeToolResult(tool, args, result)` condenses the raw result into a human-friendly one-liner:

```typescript
// Examples:
// financial_search → "Called 3 data sources"
// web_search       → "5 results"
// browser (snapshot) → "Captured page snapshot"
// read_file        → "Read file: path/to/file.txt"
// skill            → "Loaded dcf-valuation skill"
// (default)        → truncated JSON, max 80 chars
```

---

## Controllers (`src/controllers/`)

### `AgentRunnerController` (`src/controllers/agent-runner.ts`)

Owns the agent lifecycle for the current session:

```typescript
class AgentRunnerController {
  async run(query: string): AsyncGenerator<AgentEvent>
  abort(): void
}
```

- Creates one `Agent` instance (with the current model).
- Maintains `InMemoryChatHistory` for the session.
- Creates `AbortController` — wired to Escape key.
- Passes `requestToolApproval` callback to the agent.
- Maintains `sessionApprovedTools: Set<string>` — persists across queries.

### `ModelSelectionController` (`src/controllers/model-selection.ts`)

Manages provider/model selection and persistence:

- Reads current selection from `.dexter/settings.json` on startup.
- Presents a two-step picker: provider → model.
- Saves selection via `saveConfig({ provider, modelId })`.
- Validates that the required API key is present before saving.

### `InputHistoryController` (`src/controllers/input-history.ts`)

In-session input recall (up/down arrows):

- Stores submitted queries in a circular buffer.
- Up arrow: navigate to previous query.
- Down arrow: navigate forward (or clear to empty).

---

## Components (`src/components/`)

All components are pure rendering functions that accept props and return terminal layout nodes.

### `ChatLogComponent` (`src/components/chat-log.ts`)

Renders the full conversation history:

```
┌────────────────────────────────────────────┐
│ > What is Apple's P/E ratio?               │  ← user query
│                                            │
│ 🔍 financial_search   ✓ Called 2 sources  │  ← ToolEndEvent
│                                            │
│ Apple's current P/E ratio is 28.4×,       │  ← DoneEvent.answer
│ compared to the S&P 500 average of ~21×.  │
└────────────────────────────────────────────┘
```

Uses `DisplayEvent` objects — aggregated events that combine `tool_start` + `tool_end` / `tool_error` into a single display row with a completion state.

### `WorkingIndicatorComponent` (`src/components/working-indicator.ts`)

An animated spinner shown while the agent is running. Uses `thinkingVerbs` (from `src/utils/thinking-verbs.ts`) to show a randomly-selected verb (e.g., "Researching…", "Analysing…", "Crunching numbers…") while waiting for the LLM.

### `ApprovalPromptComponent` (`src/components/approval-prompt.ts`)

Renders when a sensitive tool (`write_file`, `edit_file`) needs user consent:

```
 Dexter wants to write a file:
 Path: /path/to/output.md

 [A] Allow once   [S] Allow for session   [D] Deny
```

Keyboard shortcuts: `a` / `s` / `d`. Returns an `ApprovalDecision`.

### `CustomEditor` (`src/components/custom-editor.ts`)

Multi-line input field for user queries:

- Supports multi-line input (Shift+Enter for newline, Enter to submit).
- Syntax highlighting for the input area.
- Integrates with `InputHistoryController` for up/down recall.

### `DebugPanelComponent` (`src/components/debug-panel.ts`)

Optional debug overlay (not shown by default):

- Current scratchpad file path
- Token usage (input / output / total)
- Tokens per second
- Iteration count

### `IntroComponent` (`src/components/intro.ts`)

Shown on first run or when no API keys are configured:

- Welcome message and brief description
- API key setup prompt per provider

### `ToolEventComponent` (`src/components/tool-event.ts`)

Renders a single tool call row in the chat log:

```
 🔍 financial_search(query="Apple revenue 2024")  ✓  Called 1 data source  (1.2s)
```

Status icons: `⋯` (running), `✓` (succeeded), `✗` (error), `⚠` (limit warning).

### `AnswerBoxComponent` (`src/components/answer-box.ts`)

Renders the final answer with:
- Markdown tables formatted as box tables using `markdown-table.ts`
- **Bold** text rendered in terminal bold
- Proper line wrapping for the terminal width

### `SelectListComponent` (`src/components/select-list.ts`)

Generic keyboard-navigable list selector used for provider and model selection.

### `UserQueryComponent` (`src/components/user-query.ts`)

Renders the user's submitted query in the chat log (echo).

---

## Theme (`src/theme.ts`)

Colors and styles for terminal rendering:

```typescript
export const theme = {
  primary:    '#7C3AED',  // purple
  secondary:  '#6D28D9',
  success:    '#10B981',  // green
  error:      '#EF4444',  // red
  warning:    '#F59E0B',  // amber
  muted:      '#6B7280',  // grey
  text:       '#F9FAFB',  // near-white
};

export const editorTheme = { ... };  // syntax highlighting
```

---

## Hooks (`src/hooks/`)

React-style hooks used by components:

| Hook | Purpose |
|---|---|
| `useAgentRunner` | Subscribe to agent events, manage running state |
| `useModelSelection` | Read/write current model preference |
| `useInputHistory` | Manage input history state |

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Enter` | Submit query |
| `Shift+Enter` | Newline in editor |
| `Escape` | Cancel running agent (AbortSignal) |
| `↑` / `↓` | Navigate input history |
| `/model` | Open model selector |
| `Ctrl+C` | Exit |

---

## Commands

Queries beginning with `/` are intercepted as CLI commands before reaching the agent:

| Command | Action |
|---|---|
| `/model` | Open provider/model selection |
| `/clear` | Clear the chat log |

All other input is forwarded to the agent as a research query.
