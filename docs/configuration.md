# Configuration

Dexter uses two complementary configuration systems: **environment variables** (for secrets and integration settings) and a **local JSON settings file** (for user preferences like model selection). This document covers everything you can configure and exactly how each configuration mechanism works.

---

## Environment Variables (`.env` file)

Environment variables are the standard way to configure applications without hardcoding secrets in code. Dexter loads these from a `.env` file at startup using `dotenv`.

### Getting Started

```bash
# Copy the example file to create your own
cp env.example .env

# Edit the file with your favourite text editor
nano .env   # or: vim .env, code .env, open -e .env (macOS)
```

The `.env` file is in your `.gitignore` — it will never be committed to version control, keeping your API keys private.

### LLM Provider Keys

At least one LLM provider key is required. The default provider is OpenAI.

| Variable | Provider | How to Get One | Notes |
|---|---|---|---|
| `OPENAI_API_KEY` | OpenAI | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | **Default provider**; required for default model `gpt-5.2` |
| `ANTHROPIC_API_KEY` | Anthropic | [console.anthropic.com](https://console.anthropic.com) | Enables Claude models |
| `GOOGLE_API_KEY` | Google | [aistudio.google.com](https://aistudio.google.com) | Enables Gemini models |
| `XAI_API_KEY` | xAI | [console.x.ai](https://console.x.ai) | Enables Grok models |
| `MOONSHOT_API_KEY` | Moonshot AI | [platform.moonshot.cn](https://platform.moonshot.cn) | Enables Kimi models |
| `DEEPSEEK_API_KEY` | DeepSeek | [platform.deepseek.com](https://platform.deepseek.com) | Enables DeepSeek models |
| `OPENROUTER_API_KEY` | OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) | Access to many models through one key |
| `OLLAMA_BASE_URL` | Ollama (local) | *(No key needed)* | Default: `http://127.0.0.1:11434`; requires Ollama installed locally |

**You only need keys for the providers you want to use.** Start with just `OPENAI_API_KEY` if you're trying Dexter for the first time.

### Financial Data

| Variable | Required | How to Get One | What Happens Without It |
|---|---|---|---|
| `FINANCIAL_DATASETS_API_KEY` | ✓ for most tickers | [financialdatasets.ai](https://financialdatasets.ai) | Only AAPL, NVDA, and MSFT will work (they're free); other tickers will fail |

**Note**: Three tickers are available **without an API key** for free: AAPL (Apple), NVDA (NVIDIA), and MSFT (Microsoft). This lets you test all financial features without paying. A paid key unlocks all other tickers.

### Web Search

Only one search provider is active at a time. Provider precedence: **Exa → Perplexity → Tavily** (Exa is checked first).

| Variable | Provider | Cost | Quality |
|---|---|---|---|
| `EXASEARCH_API_KEY` | Exa | Paid (free trial) | Best — neural/semantic search |
| `PERPLEXITY_API_KEY` | Perplexity | Paid | Great for current events |
| `TAVILY_API_KEY` | Tavily | Free tier available | Good — designed for AI agents |

**If none of these are set**, the `web_search` tool is not registered and Dexter cannot search the web. Financial data tools still work.

### LangSmith Tracing (Optional)

LangSmith is a platform for monitoring and debugging LLM applications. It's entirely optional — Dexter works fine without it.

| Variable | Default | Description |
|---|---|---|
| `LANGSMITH_API_KEY` | *(unset)* | Your LangSmith API key |
| `LANGSMITH_ENDPOINT` | `https://api.smith.langchain.com` | LangSmith API endpoint |
| `LANGSMITH_PROJECT` | `dexter` | Project name in LangSmith UI |
| `LANGSMITH_TRACING` | `false` | Set to `true` to enable tracing |

When tracing is enabled, every LLM call and tool execution is logged to LangSmith with full input/output details. This is extremely useful for debugging why the agent made a particular decision.

---

## Settings File (`.dexter/settings.json`)

User preferences that aren't secrets (they don't need to be kept private) are stored in `.dexter/settings.json`. This file is also gitignored, so your model preference stays on your machine.

### Schema

```typescript
interface Config {
  provider?: string;  // Provider slug: 'openai', 'anthropic', 'google', etc.
  modelId?: string;   // Full model ID: 'gpt-5.2', 'claude-sonnet-4-20250514', etc.
}
```

### Example File

```json
{
  "provider": "anthropic",
  "modelId": "claude-sonnet-4-20250514"
}
```

If this file is missing or empty, Dexter uses the default model (`gpt-5.2` on OpenAI).

### API Functions (for Developers)

The settings file is managed by `src/utils/config.ts`:

```typescript
loadConfig(): Config                // Read the whole file; returns {} if missing or corrupted
saveConfig(config: Config): boolean // Write the whole file; returns false on I/O error

getSetting<T>(key: string, defaultValue: T): T  // Read one key with a fallback default
setSetting(key: string, value: unknown): boolean // Write one key (merges with existing)
```

`getSetting` / `setSetting` handle directory creation automatically — if `.dexter/` doesn't exist, it's created.

### Legacy Migration

Older versions of Dexter stored the provider selection under the key `model` (containing a full model ID string). On every `getSetting('provider', ...)` call, `migrateModelToProvider` automatically upgrades old config files:

```typescript
const MODEL_TO_PROVIDER_MAP = {
  'gpt-5.2':           'openai',
  'claude-sonnet-4-5': 'anthropic',
  'gemini-3':          'google',
  // ... more mappings
};

// Old file: { "model": "gpt-5.2" }
// New file: { "provider": "openai" }
```

The migration runs once and saves the updated file immediately — future reads won't trigger migration again.

---

## API Key Management (`src/utils/env.ts`)

### How Key Detection Works

```typescript
checkApiKeyExists(apiKeyName: string): boolean
```

This function checks two places in order:
1. **`process.env`** — environment variables set before Dexter started (system environment or `.env` file)
2. **`.env` file on disk** — read directly as a text file (handles the case where keys were added to `.env` while Dexter was running)

```typescript
checkApiKeyExistsForProvider(providerId: string): boolean
// Resolves the apiKeyEnvVar from the PROVIDERS registry
// e.g., 'anthropic' → checks for ANTHROPIC_API_KEY
```

### How Key Saving Works

When you enter an API key through Dexter's intro screen, it's saved back to the `.env` file:

```typescript
saveApiKeyToEnv(apiKeyName: string, value: string): boolean
```

This function safely modifies the `.env` file:
- **If the key already exists**: the existing line is updated in place
- **If the key is new**: a new line is appended to the end of the file
- **Returns `false`** on any I/O error (never throws — a failed write must not crash the app)

After saving, `process.env[apiKeyName]` is also updated so the key is immediately available without restarting.

---

## The `.dexter/` Runtime Directory

All Dexter-generated files live under `.dexter/` in the current working directory. This entire directory is gitignored.

| Path | Description | Created By |
|---|---|---|
| `.dexter/settings.json` | Your model and provider preferences | `ModelSelectionController` |
| `.dexter/cache/` | Financial API response cache (subdirectory per endpoint) | `writeCache()` in `cache.ts` |
| `.dexter/scratchpad/` | JSONL logs of agent runs | `Scratchpad` class |
| `.dexter/skills/` | Project-level skill overrides | You, manually |
| `.dexter/SOUL.md` | *(Reserved for future)* Project-level soul override | Not yet implemented |

### Why `.dexter/` in the current directory?

This allows different projects to have different configurations. If you run Dexter in `/home/user/project-A`, its settings are at `/home/user/project-A/.dexter/`. If you run it in `/home/user/project-B`, its settings are separate at `/home/user/project-B/.dexter/`.

### User-Level Overrides (`~/.dexter/`)

Some overrides apply globally across all projects:

| Path | Description |
|---|---|
| `~/.dexter/SOUL.md` | Override Dexter's personality and investing philosophy globally |
| `~/.dexter/skills/` | Your personal skill library, available in all projects |

Files in `~/.dexter/` take precedence over built-in files but are overridden by project-level files in `.dexter/`.

---

## Model Selection Flow (End-to-End)

When you type `/model` in the CLI:

```
1. ModelSelectionController opens the provider selector
   Shows a list of all providers defined in PROVIDERS
   └─ OpenAI, Anthropic, Google, xAI, Moonshot, DeepSeek, OpenRouter, Ollama

2. You select a provider (e.g., "Anthropic")
   └─ checkApiKeyExistsForProvider('anthropic') → false

3. API key is missing → show the key entry prompt
   "Enter your Anthropic API key:"
   └─ You type the key and press Enter
   └─ saveApiKeyToEnv('ANTHROPIC_API_KEY', 'sk-ant-...')

4. Key is confirmed → show the model selector for Anthropic
   └─ List of known Anthropic model IDs

5. You select "claude-sonnet-4-20250514"
   └─ saveConfig({ provider: 'anthropic', modelId: 'claude-sonnet-4-20250514' })

6. UI returns to chat mode
   └─ Next query uses Claude Sonnet
```

**Models are not validated against the provider's API.** If you enter an unknown model name (e.g., a brand-new model that Dexter doesn't know about yet), Dexter will save it and attempt to use it. You'll only see an error on the first actual LLM call. This is intentional — it allows using new models immediately after a provider releases them, without waiting for Dexter to be updated.

---

## Complete `.env` Reference

Here is a fully annotated example `.env` file:

```env
# ============================================================
# LLM Providers — at least one is required
# ============================================================

# OpenAI (default provider — required for default model gpt-5.2)
OPENAI_API_KEY=sk-your-openai-key-here

# Anthropic (optional — for Claude models)
# ANTHROPIC_API_KEY=sk-ant-your-anthropic-key-here

# Google (optional — for Gemini models)
# GOOGLE_API_KEY=your-google-api-key-here

# xAI (optional — for Grok models)
# XAI_API_KEY=xai-your-xai-key-here

# Moonshot (optional — for Kimi models)
# MOONSHOT_API_KEY=your-moonshot-key-here

# DeepSeek (optional — for DeepSeek models)
# DEEPSEEK_API_KEY=sk-your-deepseek-key-here

# OpenRouter (optional — access many models through one key)
# OPENROUTER_API_KEY=sk-or-your-openrouter-key-here

# Ollama (optional — for running models locally, no API key needed)
# OLLAMA_BASE_URL=http://127.0.0.1:11434   ← default, can omit this line

# ============================================================
# Financial Data
# ============================================================

# Financial Datasets API (AAPL, NVDA, MSFT are free without this key)
# FINANCIAL_DATASETS_API_KEY=your-financial-datasets-key-here

# ============================================================
# Web Search — only one is used (Exa > Perplexity > Tavily)
# ============================================================

# Exa neural search (preferred, best quality)
# EXASEARCH_API_KEY=your-exa-key-here

# Perplexity search (good for current events)
# PERPLEXITY_API_KEY=pplx-your-perplexity-key-here

# Tavily search (free tier available)
# TAVILY_API_KEY=tvly-your-tavily-key-here

# ============================================================
# LangSmith Tracing (optional — for debugging)
# ============================================================

# LANGSMITH_API_KEY=ls__your-langsmith-key-here
# LANGSMITH_ENDPOINT=https://api.smith.langchain.com
# LANGSMITH_PROJECT=dexter
# LANGSMITH_TRACING=false   ← set to 'true' to enable
```
