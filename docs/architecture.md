# Architecture

This document explains how Dexter is structured from the top down. Even if you've never looked at the code, reading this document will give you a mental model you can use to navigate the codebase confidently.

---

## The Big Picture

Dexter is built as a series of **layers**, where each layer has one job and communicates with the layers above and below it through well-defined interfaces. This separation makes it easy to change one part (say, swap out the AI provider) without breaking everything else.

Here's the analogy: think of a restaurant. You (the customer) talk to the waiter. The waiter takes your order to the kitchen. The kitchen has different stations (grill, salad, pastry). Each station does its job and hands the result back up the chain. You never need to know which station made your food — you just get a plate.

In Dexter:
- **You** = the user typing in the terminal
- **Waiter** = the CLI interface and controllers
- **Kitchen** = the Agent and Tool Executor
- **Stations** = individual tools (finance, search, browser, etc.)
- **Plate** = the final formatted answer

---

## Layer Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│  Entry Point  (src/index.tsx)                                    │
│  - Loads .env file, launches the CLI application                 │
├──────────────────────────────────────────────────────────────────┤
│  CLI Interface  (src/cli.ts, src/components/)                    │
│  - pi-tui terminal UI: renders the chat, spinners, answer boxes  │
│  - Captures keyboard input (queries, shortcuts, /commands)       │
│  - Shows tool calls in real time as the agent works              │
├──────────────────────────────────────────────────────────────────┤
│  Controllers  (src/controllers/)                                 │
│  - AgentRunnerController: starts/stops the agent, manages history│
│  - ModelSelectionController: saves/loads the chosen AI model     │
│  - InputHistoryController: up/down arrow recall for past queries │
├──────────────────────────────────────────────────────────────────┤
│  Agent Core  (src/agent/)                                        │
│  - Agent: the main "thinking loop" — calls the LLM, processes    │
│    tool results, decides when the answer is ready                │
│  - AgentToolExecutor: routes tool calls and handles approvals    │
│  - Scratchpad: append-only log of every action (JSONL file)      │
│  - TokenCounter: keeps track of API usage costs                  │
│  - Prompts: assembles the instructions sent to the LLM           │
├──────────────────────────────────────────────────────────────────┤
│  Tool Registry  (src/tools/registry.ts)                          │
│  - Decides which tools are available based on API keys present   │
│  - Builds rich instructions so the LLM knows how to use tools    │
├────────────────┬────────────────┬──────────┬──────────┬──────────┤
│ Finance Tools  │ Search Tools   │ Browser  │Filesystem│ Skills   │
│ src/tools/     │ src/tools/     │src/tools/│src/tools/│src/      │
│ finance/       │ search/        │browser/  │filesystem│skills/   │
│                │                │          │          │          │
│ Stock prices   │ Exa (neural)   │Playwright│read_file │dcf-      │
│ Income stmt    │ Perplexity     │headless  │write_file│valuation │
│ Balance sheet  │ Tavily         │Chromium  │edit_file │          │
│ Filings (SEC)  │                │          │          │          │
├────────────────┴────────────────┴──────────┴──────────┴──────────┤
│  LLM Abstraction  (src/model/llm.ts, src/providers.ts)           │
│  - Translates "call the AI" into the right API call for each     │
│    provider (OpenAI, Anthropic, Google, xAI, Ollama, …)          │
│  - Handles retries on network errors                             │
│  - Extracts token usage from responses                           │
├──────────────────────────────────────────────────────────────────┤
│  Utilities  (src/utils/)                                         │
│  - cache.ts: saves financial API responses to disk               │
│  - config.ts: reads/writes .dexter/settings.json                 │
│  - env.ts: checks which API keys are available                   │
│  - tokens.ts: estimates context size to avoid hitting limits     │
│  - in-memory-chat-history.ts: remembers previous turns           │
└──────────────────────────────────────────────────────────────────┘
```

---

## Key Design Principles

Understanding *why* Dexter is built the way it is will help you make good decisions when extending or modifying it.

### 1. The Agent Knows Nothing About the Terminal

The `Agent.run()` method is an **async generator** — a function that produces a stream of typed event objects (`tool_start`, `tool_end`, `thinking`, `done`, etc.). The agent doesn't know or care about the terminal; it just emits events.

The CLI layer consumes these events and decides how to render them. This separation means:
- You could build a web interface on top of the same `Agent` class without changing any agent code.
- Tests can consume agent events without needing a terminal.
- The eval runner uses the same `Agent.run()` in a completely headless environment.

### 2. SOUL.md — Identity as Data, Not Code

Dexter's personality, investing philosophy, and behavior guidelines live in `SOUL.md` — a plain Markdown file. This file is loaded at startup and injected into every system prompt.

**Why does this matter?** If you want to change how Dexter behaves — say, make it more cautious about speculative stocks, or shift its methodology — you edit a Markdown file, not TypeScript code. No recompilation needed. You can even override it per-project by placing your own `SOUL.md` at `.dexter/SOUL.md` or globally at `~/.dexter/SOUL.md`.

### 3. Skills as Executable Markdown

Complex multi-step workflows like DCF valuation are encoded in `SKILL.md` files — plain Markdown with YAML frontmatter. The agent loads these instructions on demand when it needs to run a skill.

**Why does this matter?** If you want to change the DCF methodology — say, use a different WACC calculation approach — you edit a Markdown file. No TypeScript. No deployment. Skills are also version-controlled (they're just files in the repo), user-overridable, and self-documenting.

### 4. Soft Limits, Never Hard Blocks

When the agent calls the same tool too many times, Dexter emits a **warning** — it never hard-blocks the execution. Hard blocks can cause the agent to get stuck in a state it can't recover from (a "deadlock"). Warnings allow the agent to degrade gracefully and still produce an answer.

### 5. Anthropic-Style Context Management

When too much data accumulates in the AI's context window (the "memory" it can see at one time), Dexter automatically removes the oldest tool results. The removal is done in memory only — the log file on disk is never modified. This ensures the agent can always continue working even on very long research sessions.

---

## Module Map

This is a quick reference for where things live. Use it when you need to find a specific file.

### `src/agent/` — The Brain

| File | What It Does |
|---|---|
| `agent.ts` | The `Agent` class — the main loop that drives all research |
| `tool-executor.ts` | Routes tool calls, handles approvals and soft limits |
| `scratchpad.ts` | Append-only JSONL log of all tool calls; also manages context clearing |
| `token-counter.ts` | Accumulates token usage across multiple LLM calls in a run |
| `prompts.ts` | Builds the system prompt and the per-iteration user prompt |
| `run-context.ts` | Bundles mutable state (scratchpad, token counter, iteration #) for a run |
| `types.ts` | All TypeScript types: `AgentConfig`, `AgentEvent`, `DisplayEvent` |
| `index.ts` | Public exports (what other files can import from `agent/`) |

### `src/tools/` — The Capabilities

| File / Directory | What It Does |
|---|---|
| `registry.ts` | Assembles the list of active tools; builds tool descriptions for the prompt |
| `finance/` | All financial data tools (stock prices, statements, ratios, filings, news) |
| `search/` | Web search: Exa, Perplexity, Tavily wrappers |
| `browser/` | Playwright-based browser — open pages, click, type, read content |
| `fetch/` | Lightweight HTTP fetcher for simple static pages |
| `filesystem/` | `read_file`, `write_file`, `edit_file` |
| `skill.ts` | Loads a skill's Markdown instructions and returns them to the LLM |
| `types.ts` | Shared tool return type (`ToolResult`) |

### `src/skills/` — The Workflows

| File | What It Does |
|---|---|
| `loader.ts` | Parses a `SKILL.md` file using `gray-matter` (reads YAML frontmatter) |
| `registry.ts` | Discovers skill files from built-in, user-global, and project directories |
| `types.ts` | `Skill`, `SkillMetadata`, `SkillSource` type definitions |
| `dcf/SKILL.md` | The built-in DCF valuation workflow (8-step process) |
| `dcf/sector-wacc.md` | WACC reference table by industry sector |
| `index.ts` | Public exports from the skills module |

### `src/model/` — The AI Interface

| File | What It Does |
|---|---|
| `llm.ts` | `getChatModel()` factory, `callLlm()` function, retry logic, token extraction |

### `src/utils/` — Shared Helpers

| File | What It Does |
|---|---|
| `cache.ts` | Save financial API responses to `.dexter/cache/` to avoid redundant calls |
| `config.ts` | Read/write `.dexter/settings.json` (model preference, provider) |
| `env.ts` | Check if API keys exist; save new keys to `.env` |
| `tokens.ts` | Estimate token count; defines context threshold constants |
| `in-memory-chat-history.ts` | Stores conversation turns for multi-turn sessions |
| `long-term-chat-history.ts` | Persistent cross-session conversation history |
| `history-context.ts` | Formats recent history into a prompt-friendly string |
| `ai-message.ts` | Helper to extract text and check for tool calls in an LLM response |
| `errors.ts` | Classifies errors (auth failure, context overflow, network error, etc.) |
| `markdown-table.ts` | Renders markdown tables as box-style terminal tables |
| `progress-channel.ts` | Lets sub-tools (like `financial_search`) send progress updates to the UI |
| `thinking-verbs.ts` | Random "thinking" verbs for the animated spinner ("Researching…", etc.) |
| `logger.ts` | Structured debug logger (hidden from the CLI by default) |
