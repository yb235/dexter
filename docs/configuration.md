# Configuration

Dexter uses two complementary configuration systems: environment variables (secrets and integration settings) and a local JSON settings file (user preferences like model selection).

---

## Environment Variables (`.env`)

Copy `env.example` to `.env` and fill in your API keys. Variables are loaded at startup via `dotenv`.

### LLM Provider Keys

| Variable | Provider | Notes |
|---|---|---|
| `OPENAI_API_KEY` | OpenAI | Default provider |
| `ANTHROPIC_API_KEY` | Anthropic | Enables Claude models |
| `GOOGLE_API_KEY` | Google | Enables Gemini models |
| `XAI_API_KEY` | xAI | Enables Grok models |
| `OPENROUTER_API_KEY` | OpenRouter | Access to many models via one key |
| `MOONSHOT_API_KEY` | Moonshot | Enables Kimi models |
| `DEEPSEEK_API_KEY` | DeepSeek | Enables DeepSeek models |
| `OLLAMA_BASE_URL` | Ollama | Default: `http://127.0.0.1:11434` (local, no key needed) |

### Financial Data

| Variable | Required | Description |
|---|---|---|
| `FINANCIAL_DATASETS_API_KEY` | ✓ for finance tools | Financial Datasets API |

### Web Search

Only one search provider is active at a time. Provider precedence: Exa → Perplexity → Tavily.

| Variable | Provider |
|---|---|
| `EXASEARCH_API_KEY` | Exa (neural search, preferred) |
| `PERPLEXITY_API_KEY` | Perplexity |
| `TAVILY_API_KEY` | Tavily (free tier available) |

### Tracing (LangSmith)

Optional. Enables LangSmith run tracing for debugging and eval tracking.

| Variable | Default | Description |
|---|---|---|
| `LANGSMITH_API_KEY` | — | LangSmith API key |
| `LANGSMITH_ENDPOINT` | `https://api.smith.langchain.com` | LangSmith endpoint |
| `LANGSMITH_PROJECT` | `dexter` | Project name |
| `LANGSMITH_TRACING` | `false` | Set to `true` to enable |

---

## Settings File (`.dexter/settings.json`)

User preferences are persisted in `.dexter/settings.json` (gitignored). This file is read/written by `src/utils/config.ts`.

### Schema

```typescript
interface Config {
  provider?: string;  // Provider slug: 'openai', 'anthropic', 'google', etc.
  modelId?: string;   // Full model ID: 'gpt-5.2', 'claude-sonnet-4-20250514', etc.
}
```

### Example

```json
{
  "provider": "anthropic",
  "modelId": "claude-sonnet-4-20250514"
}
```

### API

```typescript
loadConfig(): Config               // Read the file; returns {} on missing/corrupt
saveConfig(config: Config): boolean // Write the file; returns false on I/O error
getSetting<T>(key, defaultValue): T // Read a single key with default
setSetting(key, value): boolean     // Write a single key
```

`getSetting` / `setSetting` handle file creation if the `.dexter/` directory doesn't exist.

### Legacy migration

Earlier versions stored the provider setting under the key `model` (a model ID string). On every `getSetting('provider', ...)` call, `migrateModelToProvider` automatically upgrades old config files:

```typescript
const MODEL_TO_PROVIDER_MAP = {
  'gpt-5.2':          'openai',
  'claude-sonnet-4-5':'anthropic',
  'gemini-3':         'google',
};
// Old: { "model": "gpt-5.2" }  →  New: { "provider": "openai" }
```

The migrated file is saved immediately so the migration only runs once.

---

## API Key Management (`src/utils/env.ts`)

### Checking for keys

```typescript
checkApiKeyExists(apiKeyName: string): boolean
// Checks process.env first, then reads .env file directly.
// Used to conditionally include tools and display setup prompts.

checkApiKeyExistsForProvider(providerId: string): boolean
// Resolves the apiKeyEnvVar from PROVIDERS and calls checkApiKeyExists.
```

### Saving keys

```typescript
saveApiKeyToEnv(apiKeyName: string, value: string): boolean
// Appends or updates the key in the .env file.
// Used by the interactive setup UI when users enter keys for the first time.
```

The `.env` file is managed safely: if the key already exists, the line is updated in place; if it doesn't exist, a new line is appended.

---

## Dexter Runtime Directory (`.dexter/`)

All Dexter-generated files live under `.dexter/` in the current working directory. This entire directory is gitignored.

| Path | Description |
|---|---|
| `.dexter/settings.json` | User preferences (model, provider) |
| `.dexter/cache/` | Financial API response cache |
| `.dexter/scratchpad/` | JSONL logs of agent runs (debug/history) |
| `.dexter/skills/` | Project-level skill overrides |
| `.dexter/SOUL.md` | *(future)* Project-level soul override |

### User-level overrides

User-global files live under `~/.dexter/`:

| Path | Description |
|---|---|
| `~/.dexter/SOUL.md` | Override agent identity/philosophy |
| `~/.dexter/skills/` | User-global skill overrides |

---

## Model Selection Flow

When the user types `/model`:

1. `ModelSelectionController` opens a provider selector (list of all `PROVIDERS`).
2. User selects a provider (e.g., Anthropic).
3. If the provider's API key is missing, a key entry prompt is shown.
4. Once the key is confirmed, a model selector shows available models for that provider.
5. The selection is saved to `.dexter/settings.json`.
6. The next query uses the new model.

Models are **not validated** against the provider's API — an unknown model name will produce an error on the first LLM call. This allows using new models immediately after a provider releases them.
