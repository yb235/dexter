# Architecture

Dexter is structured as a set of clear, composable layers. Each layer has a single responsibility and communicates with adjacent layers through well-defined interfaces.

---

## Layer Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│  Entry Point  (src/index.tsx)                                    │
│  - Loads .env, launches runCli()                                 │
├──────────────────────────────────────────────────────────────────┤
│  CLI Interface  (src/cli.ts, src/components/)                    │
│  - pi-tui terminal UI: input, streaming output, approval prompts │
│  - React-inspired component tree (pi-tui)                        │
├──────────────────────────────────────────────────────────────────┤
│  Controllers  (src/controllers/)                                 │
│  - AgentRunnerController: orchestrates Agent, chat history       │
│  - ModelSelectionController: persist/load model preference       │
│  - InputHistoryController: up/down arrow recall                  │
├──────────────────────────────────────────────────────────────────┤
│  Agent Core  (src/agent/)                                        │
│  - Agent: iterative tool-calling loop (max 10 iterations)        │
│  - AgentToolExecutor: route & execute tool calls                 │
│  - Scratchpad: append-only JSONL log, context management         │
│  - TokenCounter: accumulate usage across iterations              │
│  - Prompts: system prompt + iteration prompt builders            │
├──────────────────────────────────────────────────────────────────┤
│  Tool Registry  (src/tools/registry.ts)                          │
│  - Assembles active tools based on available API keys            │
│  - Builds rich tool descriptions for the system prompt           │
├────────────────┬─────────────────────────────────────────────────┤
│ Finance Tools  │ Search Tools  │ Browser  │ Filesystem │ Skills  │
│ src/tools/     │ src/tools/    │ src/tools│ src/tools/ │ src/    │
│ finance/       │ search/       │ /browser/│ filesystem/│ skills/ │
├────────────────┴─────────────────────────────────────────────────┤
│  LLM Abstraction  (src/model/llm.ts, src/providers.ts)           │
│  - getChatModel(): factory by model-name prefix                  │
│  - callLlm(): retry, Anthropic cache_control, token extraction   │
│  - 8 provider definitions (OpenAI, Anthropic, Google, xAI…)     │
├──────────────────────────────────────────────────────────────────┤
│  Utilities  (src/utils/)                                         │
│  - cache.ts: local JSON cache for financial API responses        │
│  - config.ts: read/write .dexter/settings.json                   │
│  - env.ts: API key discovery & persistence                       │
│  - tokens.ts: rough token estimation (3.5 chars/token)           │
│  - in-memory-chat-history.ts: multi-turn conversation state      │
└──────────────────────────────────────────────────────────────────┘
```

---

## Module Map

### `src/agent/`

| File | Responsibility |
|---|---|
| `agent.ts` | `Agent` class — the core loop |
| `tool-executor.ts` | `AgentToolExecutor` — dispatches & wraps tool calls |
| `scratchpad.ts` | `Scratchpad` — append-only JSONL, soft limits, context clearing |
| `token-counter.ts` | `TokenCounter` — accumulate `TokenUsage` across iterations |
| `prompts.ts` | `buildSystemPrompt`, `buildIterationPrompt`, `loadSoulDocument` |
| `run-context.ts` | `RunContext` — mutable state for a single agent run |
| `types.ts` | All TypeScript types: `AgentConfig`, `AgentEvent`, `DisplayEvent` |
| `index.ts` | Public API barrel |

### `src/tools/`

| File / Directory | Responsibility |
|---|---|
| `registry.ts` | `getToolRegistry`, `getTools`, `buildToolDescriptions` |
| `finance/` | Financial data tools (stock price, statements, metrics, etc.) |
| `search/` | Web search: Exa, Perplexity, Tavily wrappers |
| `browser/` | Playwright-based browser actions |
| `fetch/` | Lightweight `web_fetch` for plain HTTP content |
| `filesystem/` | `read_file`, `write_file`, `edit_file` |
| `skill.ts` | `skillTool` — loads and returns SKILL.md instructions |
| `types.ts` | Shared tool types (`ToolResult`) |

### `src/skills/`

| File | Responsibility |
|---|---|
| `loader.ts` | Parse SKILL.md files with `gray-matter` |
| `registry.ts` | Discover & cache skills from three source tiers |
| `types.ts` | `Skill`, `SkillMetadata`, `SkillSource` |
| `dcf/SKILL.md` | Built-in DCF valuation workflow |
| `dcf/sector-wacc.md` | WACC reference table by sector |
| `index.ts` | Public API barrel |

### `src/model/`

| File | Responsibility |
|---|---|
| `llm.ts` | `getChatModel`, `callLlm`, `getFastModel` |

### `src/utils/`

| File | Responsibility |
|---|---|
| `cache.ts` | `readCache`, `writeCache`, `buildCacheKey` |
| `config.ts` | `loadConfig`, `saveConfig`, `getSetting`, `setSetting` |
| `env.ts` | `checkApiKeyExists`, `saveApiKeyToEnv` |
| `tokens.ts` | `estimateTokens`, `CONTEXT_THRESHOLD`, `KEEP_TOOL_USES` |
| `in-memory-chat-history.ts` | Multi-turn history with `getRecentTurns` |
| `long-term-chat-history.ts` | Persistent cross-session history |
| `history-context.ts` | `buildHistoryContext` — format history for prompt |
| `ai-message.ts` | `extractTextContent`, `hasToolCalls` |
| `errors.ts` | `classifyError`, `isNonRetryableError`, `isContextOverflowError` |
| `markdown-table.ts` | Markdown table rendering helper |
| `progress-channel.ts` | `ProgressChannel` — subagent progress events |
| `thinking-verbs.ts` | Random "thinking" verb selection for UI |
| `logger.ts` | Structured logger (never exposes logs to CLI by default) |

---

## Key Design Principles

### 1. Separation of streaming from execution
The `Agent.run()` method is an `AsyncGenerator` that yields typed `AgentEvent` objects. The CLI consumes these events and re-renders the terminal in real time. The agent itself knows nothing about the terminal — it only emits events.

### 2. SOUL.md — identity as data, not code
Agent identity and investing philosophy live in a plain Markdown file (`SOUL.md`) that is loaded at startup and injected into the system prompt. Users can override it by placing their own `~/.dexter/SOUL.md`.

### 3. Skills as executable Markdown
Complex multi-step workflows (e.g., DCF valuation) are encoded in `SKILL.md` files with YAML frontmatter. The `skill` tool returns these instructions to the LLM at runtime, so workflows are versionable, inspectable, and user-overridable without code changes.

### 4. Soft limits, never hard blocks
Tool usage limits are advisory. The scratchpad emits warnings when a tool is called more than 3 times or with similar queries, but never prevents execution. Hard blocks can deadlock an agent; warnings allow graceful degradation.

### 5. Anthropic-style context management
Full tool results stay in context for accurate reasoning. When the estimated context exceeds 100 000 tokens, the oldest results are pruned in-memory (the JSONL log on disk is never mutated). This matches Anthropic's recommended approach over inline summarization.
