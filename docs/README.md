# Dexter Documentation

Welcome! This documentation is written for **everyone** — whether you're a first-time developer, a finance professional who wants to understand how the tool works under the hood, or an experienced engineer diving into the codebase for the first time.

---

## What Is Dexter?

Dexter is a **command-line AI agent** designed specifically for **deep financial research**. You type a question in your terminal — like *"What is Apple's intrinsic value?"* — and Dexter thinks, gathers data from multiple sources, validates its own work, and returns a detailed, data-backed answer.

Think of it like having a tireless junior analyst who:
- Knows how to read SEC filings (10-K, 10-Q, 8-K)
- Can look up real-time stock prices and historical financial statements
- Can search the web for news and context
- Knows how to run a DCF (Discounted Cash Flow) valuation from scratch
- Never gets tired and always shows its work

### What Makes Dexter Different From ChatGPT?

ChatGPT and similar chat interfaces answer questions based on information baked into their training data, which has a knowledge cutoff date. Dexter is different in two key ways:

1. **It fetches live, real data.** When you ask about Apple's revenue, Dexter calls a financial data API and retrieves the actual latest numbers — not its best guess from training data.
2. **It uses an agent loop.** Dexter can call multiple tools in sequence, check its own intermediate results, and try again if something seems wrong — all automatically, without you needing to guide it step by step.

---

## Technology Stack (Plain English)

| Technology | What It Is | Why Dexter Uses It |
|---|---|---|
| **TypeScript** | A programming language (JavaScript with types) | Catches bugs before they happen; good for large codebases |
| **Bun** | A fast JavaScript runtime (like Node.js but faster) | Faster startup, built-in test runner, better ESM support |
| **LangChain** | A library that makes it easier to build AI agents | Handles tool-binding, message formatting, and LLM calls |
| **pi-tui** | A React-inspired framework for building terminal UIs | Makes the chat interface look good in a terminal window |
| **Playwright** | A browser automation library | Lets Dexter open websites and read their content |

---

## Table of Contents

| Document | What You'll Learn |
|---|---|
| [architecture.md](./architecture.md) | The big picture — how all the pieces fit together |
| [data-flow.md](./data-flow.md) | Step-by-step trace of how your question becomes an answer |
| [agent-architecture.md](./agent-architecture.md) | How the "brain" of Dexter works — the agent loop, memory, and events |
| [llm-providers.md](./llm-providers.md) | How to use OpenAI, Anthropic, Google, and other AI providers |
| [tools.md](./tools.md) | All the capabilities Dexter has (search, browse, read files, etc.) |
| [finance-tools.md](./finance-tools.md) | Deep dive into every financial data tool and what data it returns |
| [search-browser.md](./search-browser.md) | Web search and browser automation explained |
| [skills.md](./skills.md) | How complex workflows like DCF valuation are defined and run |
| [cli-interface.md](./cli-interface.md) | The terminal UI — components, keyboard shortcuts, and commands |
| [configuration.md](./configuration.md) | All environment variables, API keys, and settings explained |
| [caching-tokens.md](./caching-tokens.md) | How Dexter saves money by caching data and managing AI context |
| [evals.md](./evals.md) | How Dexter's accuracy is measured and tested |

---

## Quick Start

> **Before you start**: You need [Bun](https://bun.com) installed. Bun is the runtime that executes Dexter. Install it with:
> ```bash
> curl -fsSL https://bun.com/install | bash   # macOS/Linux
> ```
> On Windows: `powershell -c "irm bun.sh/install.ps1|iex"`

### Step 1 — Clone and Install

```bash
# Download the Dexter source code
git clone https://github.com/virattt/dexter.git
cd dexter

# Install all dependencies (like npm install, but using Bun)
bun install
```

### Step 2 — Configure API Keys

Dexter needs API keys to talk to AI models and financial data services. These are secret passwords that grant access to paid services.

```bash
# Copy the example file to create your own .env file
cp env.example .env

# Open .env in a text editor and fill in your keys
# At minimum, you need OPENAI_API_KEY to use the default model
```

Your `.env` file will look like this:

```env
# REQUIRED: Your OpenAI API key (get one at https://platform.openai.com/api-keys)
OPENAI_API_KEY=sk-...your-key-here...

# REQUIRED for financial data: Financial Datasets API key
# AAPL, NVDA, MSFT are free; all other tickers require a paid key
FINANCIAL_DATASETS_API_KEY=your-key-here

# OPTIONAL: For web search capability
EXASEARCH_API_KEY=your-exa-key   # preferred (neural search)
# or
TAVILY_API_KEY=your-tavily-key   # free tier available
```

See [configuration.md](./configuration.md) for the full list of supported variables.

### Step 3 — Run Dexter

```bash
bun run start
```

You'll see a terminal interface. Type your financial question and press Enter. For example:
- `What is Apple's current P/E ratio?`
- `Summarize Microsoft's most recent 10-K filing`
- `Run a DCF valuation on NVDA`

### Other Useful Commands

```bash
# Development mode — automatically restarts when you change code
bun run dev

# Type-check the TypeScript code (find errors without running)
bun run typecheck

# Run unit tests
bun test

# Run evaluation suite (tests Dexter's accuracy on financial questions)
bun run src/evals/run.ts
```

---

## In-App Commands

Once Dexter is running, you can type special commands that start with `/`:

| Command | What It Does |
|---|---|
| `/model` | Switch to a different AI model (e.g., Claude, Gemini) |
| `/clear` | Clear the chat history from the screen |

Keyboard shortcuts:

| Key | Action |
|---|---|
| `Enter` | Submit your question |
| `Shift+Enter` | Add a new line to your question |
| `Escape` | Cancel a running query |
| `↑` / `↓` | Recall previous questions |
| `Ctrl+C` | Exit Dexter |

---

## Repository Layout

Here is what each folder and file does:

```
dexter/
├── src/                    # All source code lives here
│   ├── agent/              # The "brain" — agent loop, scratchpad, token management
│   │   ├── agent.ts        # Main Agent class with the run loop
│   │   ├── tool-executor.ts# Routes and runs tool calls from the LLM
│   │   ├── scratchpad.ts   # Keeps a log of everything the agent does
│   │   ├── token-counter.ts# Tracks how many tokens have been used
│   │   ├── prompts.ts      # Builds the system prompt and iteration prompts
│   │   └── types.ts        # TypeScript type definitions for agent events
│   │
│   ├── cli.ts              # The terminal UI app (entry point for the UI)
│   ├── index.tsx           # Process entry point (loads .env, starts the app)
│   │
│   ├── components/         # Visual building blocks for the terminal UI
│   │   ├── chat-log.ts     # Renders the full conversation
│   │   ├── answer-box.ts   # Renders the final answer with formatting
│   │   ├── tool-event.ts   # Renders a single tool call (spinner, checkmark, etc.)
│   │   └── ...
│   │
│   ├── controllers/        # Business logic that connects UI to agent
│   │   ├── agent-runner.ts # Manages agent lifecycle, chat history, abort
│   │   ├── model-selection.ts # Handles /model command and settings
│   │   └── input-history.ts   # Up/down arrow recall of previous queries
│   │
│   ├── model/
│   │   └── llm.ts          # Unified interface to all AI providers
│   │
│   ├── providers.ts        # Registry of all supported AI providers
│   │
│   ├── tools/              # All the things Dexter can do
│   │   ├── finance/        # Stock prices, financial statements, filings
│   │   ├── search/         # Web search (Exa, Perplexity, Tavily)
│   │   ├── browser/        # Playwright browser automation
│   │   ├── fetch/          # Simple HTTP page fetching
│   │   ├── filesystem/     # Read/write local files
│   │   ├── skill.ts        # Loads and returns skill instructions
│   │   └── registry.ts     # Assembles all active tools at startup
│   │
│   ├── skills/             # Complex workflow definitions
│   │   ├── dcf/            # Built-in DCF valuation skill
│   │   │   ├── SKILL.md    # The DCF workflow instructions (Markdown)
│   │   │   └── sector-wacc.md  # WACC reference table by industry
│   │   ├── loader.ts       # Parses SKILL.md files
│   │   └── registry.ts     # Discovers skills from multiple locations
│   │
│   ├── evals/              # Accuracy testing system
│   │   ├── run.ts          # Eval runner entry point
│   │   └── dataset/        # CSV file of test questions and expected answers
│   │
│   └── utils/              # Shared helper utilities
│       ├── cache.ts         # Saves API responses to disk to avoid repeat calls
│       ├── config.ts        # Reads/writes .dexter/settings.json
│       ├── env.ts           # Checks and saves API keys
│       └── tokens.ts        # Estimates how many tokens a text uses
│
├── docs/                   # You are here — all documentation
├── SOUL.md                 # Dexter's personality and investing philosophy
├── AGENTS.md               # Instructions for AI coding assistants
├── env.example             # Template for your .env file
├── package.json            # Project metadata and scripts
└── tsconfig.json           # TypeScript compiler settings
```

---

## How Dexter Answers a Question (Overview)

Here is the short version of what happens when you type a question:

1. **You type a question** → The terminal UI captures it.
2. **The agent starts** → Dexter reads your question and figures out what information it needs.
3. **Tool calls** → Dexter calls tools (e.g., `financial_search`, `web_search`) to gather data. You can see these happening in real time in the terminal.
4. **Iteration** → If the data gathered isn't enough, Dexter calls more tools (up to 10 iterations).
5. **Final answer** → Once Dexter has enough information, it generates a structured, markdown-formatted answer.
6. **Display** → The answer appears in the terminal, formatted with tables and bold text where appropriate.

For the detailed version, see [data-flow.md](./data-flow.md).
