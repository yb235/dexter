# Caching and Token Management

---

## Local File Cache (`src/utils/cache.ts`)

Dexter caches financial API responses on disk to avoid redundant network calls. Financial statement data is historical and immutable once published — the same query will always return the same result, making aggressive caching safe.

### Storage layout

```
.dexter/cache/
├── prices/
│   ├── AAPL_a1b2c3d4e5f6.json
│   └── MSFT_b2c3d4e5f6a1.json
├── financials_income_statements/
│   └── AAPL_c3d4e5f6a1b2.json
├── financials_balance_sheets/
│   └── AAPL_d4e5f6a1b2c3.json
└── financials_cash_flow_statements/
    └── AAPL_e5f6a1b2c3d4.json
```

### Cache entry schema

```typescript
interface CacheEntry {
  endpoint: string;                       // '/financials/income-statements/'
  params:   Record<string, unknown>;      // { ticker: 'AAPL', period: 'annual', limit: 5 }
  data:     Record<string, unknown>;      // the API response payload
  url:      string;                       // full URL that was fetched
  cachedAt: string;                       // ISO 8601 timestamp
}
```

### Cache key generation

```typescript
buildCacheKey(endpoint, params): string
```

1. Filter out `undefined` / `null` params.
2. Sort params alphabetically (so insertion order doesn't matter).
3. Build canonical string: `{endpoint}?key1=val1&key2=val2`.
4. MD5-hash the canonical string, take the first 12 hex characters.
5. Clean the endpoint: `/prices/` → `prices`.
6. If params include `ticker`, prefix the filename for human readability.

Result: `prices/AAPL_a1b2c3d4e5f6.json`

**Why MD5?** Not for security — for determinism and short filenames. The same params always produce the same 12-character hash.

### API

```typescript
readCache(endpoint, params): { data, url } | null
writeCache(endpoint, params, data, url): void
```

`readCache`:
- Returns `null` on cache miss.
- Validates the entry shape (`isValidCacheEntry`); removes corrupt files and returns `null`.
- Never throws.

`writeCache`:
- Creates the directory if it doesn't exist.
- Logs a warning on I/O error but **never throws** — a cache write failure must not interrupt a financial query.

### Opt-in caching

Callers opt into caching by passing `{ cacheable: true }` to `callApi()`:

```typescript
// In finance/api.ts:
if (options?.cacheable) {
  const cached = readCache(endpoint, params);
  if (cached) return cached;  // ← cache hit, no network call
}

const data = await fetch(url, { headers });

writeCache(endpoint, params, data, url);  // ← store for future requests
return { data, url };
```

All financial statement endpoints are marked cacheable. Real-time data (stock prices, news) is **not** cached because it changes frequently.

### Cache lifetime

Cache entries have **no expiry**. They persist indefinitely. This is intentional for historical financial data (annual/quarterly statements never change). For development and debugging you can manually delete files under `.dexter/cache/`.

---

## Token Estimation (`src/utils/tokens.ts`)

Dexter does not use model-specific tokenizers for context management. Instead it uses a simple heuristic:

```typescript
export function estimateTokens(text: string): number {
  return Math.ceil(text.length / 3.5);
}
```

**Why 3.5?** JSON is denser than prose (lots of numbers and punctuation). The 3.5 chars/token ratio is conservative — it slightly **underestimates** token count, which means the context threshold is triggered a little earlier than strictly necessary. This is the safer direction: better to clear slightly too early than to hit the provider's hard context limit.

### Constants

```typescript
export const TOKEN_BUDGET    = 150_000;  // max context for final answer generation
export const CONTEXT_THRESHOLD = 100_000; // trigger for proactive context clearing
export const KEEP_TOOL_USES  = 5;        // most recent results to keep after clearing
```

`CONTEXT_THRESHOLD` matches Anthropic's recommended value. `TOKEN_BUDGET` is a higher watermark used when building the final answer prompt.

---

## Token Counting (`src/agent/token-counter.ts`)

Actual token counts (not estimates) are accumulated across every LLM call in an agent run:

```typescript
class TokenCounter {
  add(usage?: TokenUsage): void           // accumulate (no-op if undefined)
  getUsage(): TokenUsage | undefined      // current total
  getTokensPerSecond(elapsedMs): number | undefined
}

interface TokenUsage {
  inputTokens: number;
  outputTokens: number;
  totalTokens: number;
}
```

Token usage is extracted from LLM response metadata by `extractUsage()` in `src/model/llm.ts`:

```typescript
// LangChain standard (most providers via usage_metadata):
result.usage_metadata.{ input_tokens, output_tokens, total_tokens }

// OpenAI legacy (via response_metadata.usage):
result.response_metadata.usage.{ prompt_tokens, completion_tokens, total_tokens }
```

The accumulated total is reported in `DoneEvent.tokenUsage` and displayed in the debug panel.

---

## Anthropic Prompt Caching

A special optimisation for Anthropic models — not controlled by the file cache, but worth documenting here.

The system prompt (5–10k tokens) is sent with `cache_control: { type: 'ephemeral' }`:

```typescript
new SystemMessage({
  content: [{
    type: 'text',
    text: systemPrompt,
    cache_control: { type: 'ephemeral' }
  }]
})
```

**Effect**: Anthropic caches this prefix server-side. On subsequent calls within the same session (same system prompt, new user turns), Anthropic charges only for the uncached portion. This typically reduces input token costs by **~90%** for the system prompt component, which is significant since the system prompt is sent on every iteration.

**Why only Anthropic?** OpenAI and Google have their own automatic prompt caching that activates transparently without explicit flags. Only Anthropic requires explicit opt-in via `cache_control`.
