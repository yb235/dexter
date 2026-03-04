# LLM Providers

Dexter can use AI models from eight different companies. This document explains what LLM providers are, how Dexter chooses which one to use, how to switch between them, and how to add a new one.

---

## What Is an LLM Provider?

An **LLM** (Large Language Model) is the AI "brain" that powers Dexter. Examples include:
- **GPT-5** from OpenAI
- **Claude** from Anthropic
- **Gemini** from Google
- **Grok** from xAI (Elon Musk's AI company)

An **LLM provider** is the company whose API Dexter calls to get AI responses. Each provider has its own:
- API URL (where you send the request)
- Authentication method (API key in a header)
- Model names (e.g., `gpt-5.2`, `claude-sonnet-4-20250514`)
- Pricing structure

Dexter abstracts all of this behind a single unified interface — you just pick a model name, and Dexter figures out the rest.

---

## Provider Registry (`src/providers.ts`)

All supported providers are defined in a single array called `PROVIDERS`. This is the authoritative list:

```typescript
interface ProviderDef {
  id: string;           // Internal slug: 'openai', 'anthropic', etc.
  displayName: string;  // Human-readable name shown in the UI
  modelPrefix: string;  // Prefix in model names used for auto-detection
                        // e.g., 'claude-' means any model starting with 'claude-' → Anthropic
  apiKeyEnvVar?: string;// The .env variable name for this provider's API key
  fastModel?: string;   // Cheaper/faster model used for internal sub-tasks
}
```

| id | displayName | modelPrefix | apiKeyEnvVar | fastModel |
|---|---|---|---|---|
| `openai` | OpenAI | *(empty — default)* | `OPENAI_API_KEY` | `gpt-4.1` |
| `anthropic` | Anthropic | `claude-` | `ANTHROPIC_API_KEY` | `claude-haiku-4-5` |
| `google` | Google | `gemini-` | `GOOGLE_API_KEY` | `gemini-3-flash-preview` |
| `xai` | xAI | `grok-` | `XAI_API_KEY` | `grok-4-1-fast-reasoning` |
| `moonshot` | Moonshot | `kimi-` | `MOONSHOT_API_KEY` | `kimi-k2-5` |
| `deepseek` | DeepSeek | `deepseek-` | `DEEPSEEK_API_KEY` | `deepseek-chat` |
| `openrouter` | OpenRouter | `openrouter:` | `OPENROUTER_API_KEY` | `openrouter:openai/gpt-4o-mini` |
| `ollama` | Ollama | `ollama:` | *(none — local, no key needed)* | *(none)* |

### What Is OpenRouter?

OpenRouter is a service that gives you access to many different AI models through a single API key and endpoint. Instead of signing up for OpenAI, Anthropic, AND Google separately, you can sign up for OpenRouter and access all of them. Useful for comparing models or accessing models you don't have direct API access to.

### What Is Ollama?

Ollama lets you run AI models locally on your own computer, with no internet connection and no API key required. Great for privacy or offline use. You need to install Ollama separately and download a model first.

---

## How Provider Routing Works

When you tell Dexter to use a model like `claude-sonnet-4-20250514`, Dexter needs to figure out that this is an Anthropic model and call the Anthropic API. This is done by `resolveProvider()`:

```typescript
// Examples:
// 'claude-sonnet-4-20250514' → starts with 'claude-' → Anthropic
// 'gpt-5.2'                  → no matching prefix → OpenAI (the default)
// 'gemini-3-flash'           → starts with 'gemini-' → Google
// 'openrouter:openai/gpt-4o' → starts with 'openrouter:' → OpenRouter
// 'ollama:llama3'            → starts with 'ollama:' → Ollama

export function resolveProvider(modelName: string): ProviderDef {
  return PROVIDERS.find(p => p.modelPrefix && modelName.startsWith(p.modelPrefix))
    ?? defaultProvider; // OpenAI is the default if no prefix matches
}
```

**Why does OpenAI have an empty prefix?** Because it's the default. If a model name doesn't match any other prefix, Dexter assumes it's an OpenAI model. This is intentional — OpenAI is the most commonly used provider and has the widest variety of model names.

---

## Chat Model Factory (`src/model/llm.ts`)

`getChatModel(modelName, streaming)` takes a model name and returns the appropriate LangChain chat model object.

```typescript
const MODEL_FACTORIES: Record<string, ModelFactory> = {
  anthropic:   (name, opts) => new ChatAnthropic({ model: name, ...opts }),
  google:      (name, opts) => new ChatGoogleGenerativeAI({ model: name, ...opts }),

  // These three use OpenAI-compatible APIs — they accept the same format as OpenAI
  // but point to different base URLs
  xai:         (name, opts) => new ChatOpenAI({ model: name,
                                  baseURL: 'https://api.x.ai/v1', ...opts }),
  openrouter:  (name, opts) => new ChatOpenAI({ model: name.replace(/^openrouter:/, ''),
                                  baseURL: 'https://openrouter.ai/api/v1', ...opts }),
  moonshot:    (name, opts) => new ChatOpenAI({ model: name,
                                  baseURL: 'https://api.moonshot.cn/v1', ...opts }),
  deepseek:    (name, opts) => new ChatOpenAI({ model: name,
                                  baseURL: 'https://api.deepseek.com', ...opts }),

  // Local model via Ollama — no API key, uses local server
  ollama:      (name, opts) => new ChatOllama({
                                  model: name.replace(/^ollama:/, ''),
                                  baseUrl: process.env.OLLAMA_BASE_URL }),
};

// Default: OpenAI (for gpt-* and any unrecognised model names)
const DEFAULT_FACTORY: ModelFactory = (name, opts) => new ChatOpenAI({ model: name, ...opts });
```

**An important note about OpenAI-compatible APIs**: xAI, OpenRouter, Moonshot, and DeepSeek all expose their APIs in the same format as OpenAI. This means Dexter can use the `ChatOpenAI` class for all of them — just changing the `baseURL` to point at their respective servers. This dramatically reduces the amount of code needed to support new providers.

---

## `callLlm` — The Unified LLM Call Function

All LLM calls in Dexter go through a single function: `callLlm()`. Whether the agent is calling the main model for reasoning or a fast model for tool routing, it all flows through here.

```typescript
export async function callLlm(
  prompt: string,
  options: {
    model?: string;                       // Which model to use
    systemPrompt?: string;                // The system instructions
    outputSchema?: z.ZodType<unknown>;    // If provided, forces structured JSON output
    tools?: StructuredToolInterface[];    // If provided, enables tool calling
    signal?: AbortSignal;                 // Wired to the Escape key
  }
): Promise<LlmResult>
```

### Step 1 — Build the Runnable

```
getChatModel(model)
  ├─ If outputSchema provided → llm.withStructuredOutput(schema)
  │    This forces the LLM to return JSON matching the schema — no free-text
  ├─ If tools provided → llm.bindTools(tools)
  │    This tells the LLM which tools it can call and their schemas
  └─ Otherwise → raw llm (free text response)
```

### Step 2 — Build the Messages

The format of messages sent to the LLM differs by provider:

**For Anthropic (Claude):**
```typescript
[
  new SystemMessage({
    content: [{
      type: 'text',
      text: systemPrompt,
      cache_control: { type: 'ephemeral' }   // ← Anthropic's prompt caching flag
    }]
  }),
  new HumanMessage(userPrompt)
]
```

The `cache_control: { type: 'ephemeral' }` tells Anthropic: "cache this system prompt on your servers." On subsequent calls within the same session (same system prompt prefix), Anthropic charges only for the *new* user message, not the system prompt. This saves approximately **90% on input token costs** for the system prompt, which matters because the system prompt is 5–10k tokens and is resent on every iteration of the agent loop.

**For all other providers:**
```typescript
ChatPromptTemplate.fromMessages([
  ['system', systemPrompt],
  ['user', '{prompt}']
]).pipe(runnable)
```

OpenAI and Google have their own automatic prompt caching that activates transparently, without requiring explicit flags.

### Step 3 — Invoke with Retry

```typescript
await withRetry(() => runnable.invoke(messages, { signal }), provider.displayName)
```

The retry policy:
- **Maximum 3 attempts**
- **Exponential backoff**: 500ms → 1s → 2s between attempts
- **Non-retryable errors throw immediately**: authentication failures (wrong API key), invalid model names, and rate limit errors that indicate a permanent problem
- **Retryable errors**: network timeouts, temporary server errors (5xx responses)

`classifyError(message)` categorises each error to determine whether to retry. This prevents wasting time and money retrying errors that will never succeed.

### Step 4 — Extract Token Usage

```typescript
function extractUsage(result): TokenUsage | undefined
```

Different providers report token usage in different fields of the response. `extractUsage` normalises these into a single consistent format:

| Provider format | Fields |
|---|---|
| LangChain standard | `result.usage_metadata.{ input_tokens, output_tokens, total_tokens }` |
| OpenAI legacy | `result.response_metadata.usage.{ prompt_tokens, completion_tokens, total_tokens }` |

---

## Fast Models

Many internal operations don't need the most powerful (and expensive) model. The `financial_search` tool, for example, uses a lightweight model to route queries to the right sub-tool. This is called a "fast model."

`getFastModel(providerSlug, fallbackModel)` looks up the `fastModel` from the provider's definition:

```typescript
getFastModel('anthropic', 'claude-sonnet-4')  → 'claude-haiku-4-5'
getFastModel('openai',    'gpt-5.2')          → 'gpt-4.1'
getFastModel('ollama',    'ollama:llama3')    → 'ollama:llama3'  // no fast model defined → use the same model
getFastModel('google',    'gemini-3')         → 'gemini-3-flash-preview'
```

Using fast models for sub-tasks can reduce costs significantly:
- Claude Haiku is ~15× cheaper per token than Claude Sonnet
- GPT-4.1 is cheaper than GPT-5.2 for simple routing decisions

The fast model is always the same provider as the user's primary model, so you only need one set of API credentials.

---

## Default Model

```typescript
export const DEFAULT_MODEL    = 'gpt-5.2';
export const DEFAULT_PROVIDER = 'openai';
```

If no model is configured, Dexter uses GPT-5.2 from OpenAI. Users change the model with the `/model` command in the CLI. The selection is persisted to `.dexter/settings.json` and survives restarts.

---

## Switching Models (User Instructions)

1. Type `/model` in the CLI and press Enter
2. Use arrow keys to select a provider (e.g., "Anthropic")
3. If the API key for that provider is missing, you'll be prompted to enter it
4. Use arrow keys to select a specific model (e.g., "claude-sonnet-4-20250514")
5. Press Enter — the selection is saved immediately

The next query you send will use the new model. You don't need to restart Dexter.

---

## Adding a New Provider (Developer Guide)

1. **Add to `PROVIDERS`** in `src/providers.ts`:
   ```typescript
   {
     id: 'myprovider',
     displayName: 'My Provider',
     modelPrefix: 'myprovider:',
     apiKeyEnvVar: 'MYPROVIDER_API_KEY',
     fastModel: 'myprovider:fast-model',
   }
   ```

2. **Add a factory function** in `MODEL_FACTORIES` in `src/model/llm.ts`:
   ```typescript
   myprovider: (name, opts) => new ChatOpenAI({
     model: name.replace(/^myprovider:/, ''),
     baseURL: 'https://api.myprovider.com/v1',
     apiKey: process.env.MYPROVIDER_API_KEY,
     ...opts
   })
   ```
   If the provider uses an OpenAI-compatible API (very common), use `ChatOpenAI` as shown. If not, use the appropriate LangChain class.

3. **Add the API key variable** to `src/utils/env.ts` if you want interactive key-entry support.

4. **Add to `.env.example`** so new users know it exists.

No other files need to change. The new provider will automatically appear in the `/model` selector.
