# Dexter Documentation

Dexter is a CLI-based AI agent for deep financial research, built with TypeScript, [pi-tui](https://github.com/mariozechner/pi-tui) (a React-inspired terminal UI framework), and LangChain.

---

## Table of Contents

| Document | Description |
|---|---|
| [architecture.md](./architecture.md) | Overall system architecture, layer diagram, and module map |
| [data-flow.md](./data-flow.md) | How a user query travels from CLI input to a final answer |
| [agent-architecture.md](./agent-architecture.md) | Agent loop, scratchpad, context management, and event system |
| [llm-providers.md](./llm-providers.md) | Multi-provider LLM abstraction, factory pattern, retry, token extraction |
| [tools.md](./tools.md) | Tool registry, conditional inclusion, executor, and approval flow |
| [finance-tools.md](./finance-tools.md) | All financial data tools, the Financial Datasets API, and caching |
| [search-browser.md](./search-browser.md) | Web search providers (Exa/Perplexity/Tavily) and Playwright browser tool |
| [skills.md](./skills.md) | SKILL.md format, skill loader, registry, and the built-in DCF skill |
| [cli-interface.md](./cli-interface.md) | Ink/React terminal UI, components, hooks, and controllers |
| [configuration.md](./configuration.md) | Environment variables, settings.json, API key management |
| [caching-tokens.md](./caching-tokens.md) | Local file cache for API responses and token estimation/counting |
| [evals.md](./evals.md) | Evaluation runner, LangSmith integration, and the eval UI |

---

## Quick Start

```bash
# Install dependencies
bun install

# Run the CLI
bun run start

# Development (watch mode)
bun run dev

# Type-check
bun run typecheck

# Tests
bun test
```

## Repository Layout

```
dexter/
├── src/
│   ├── agent/          # Core agent loop, scratchpad, token counter, types
│   ├── cli.ts          # CLI entry point (pi-tui based)
│   ├── components/     # pi-tui UI components
│   ├── controllers/    # Agent runner, model selection, input history
│   ├── evals/          # LangSmith evaluation runner
│   ├── gateway/        # (reserved)
│   ├── index.tsx       # Process entry point
│   ├── model/          # LLM abstraction (llm.ts)
│   ├── providers.ts    # Canonical provider registry
│   ├── skills/         # SKILL.md-based extensible workflows
│   ├── theme.ts        # Terminal color theme
│   ├── tools/          # All tools (finance, search, browser, filesystem, skill)
│   ├── types.ts        # Shared types
│   └── utils/          # Cache, config, env, tokens, history, etc.
├── SOUL.md             # Agent identity & investing philosophy
├── AGENTS.md           # Coding agent instructions
├── docs/               # This documentation
├── scripts/            # Release scripts
├── env.example         # Template for .env
└── package.json
```
