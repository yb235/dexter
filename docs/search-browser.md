# Search and Browser Tools

---

## Web Search (`src/tools/search/`)

Dexter supports three web search providers under a single tool name `web_search`. The active provider is determined at startup based on which API keys are present. All three expose the same tool interface to the LLM.

### Provider precedence

```
if EXASEARCH_API_KEY  → use Exa (preferred — neural search)
else if PERPLEXITY_API_KEY → use Perplexity
else if TAVILY_API_KEY → use Tavily (free tier available)
else → web_search tool is NOT registered
```

This allows users to start with the free Tavily tier and upgrade to a premium provider without changing any configuration or code.

### Schema (all providers)

```typescript
schema: z.object({
  query: z.string()  // natural language search query
})
```

### Exa (`src/tools/search/exa.ts`)

Uses the official [`langchain-exa`](https://github.com/langchain-ai/langchain-exa) integration (`ExaSearchResults`). Exa is a neural search engine that understands semantic meaning better than keyword-based engines.

```typescript
// Lazy initialisation — deferred until first call to avoid startup failure
let exaTool: ExaSearchResults | null = null;
function getExaTool(): ExaSearchResults {
  if (!exaTool) exaTool = new ExaSearchResults({ ...options });
  return exaTool;
}
```

Returns: list of results with title, URL, published date, highlights, and content excerpts.

### Perplexity (`src/tools/search/perplexity.ts`)

Wraps Perplexity's API (OpenAI-compatible endpoint at `https://api.perplexity.ai`) with `ChatOpenAI`. Perplexity is particularly good for current events and recent news.

### Tavily (`src/tools/search/tavily.ts`)

Uses the official `@langchain/community` Tavily integration. Tavily offers a free tier suitable for development and light use.

### Result format

All search tools return results formatted as a consistent structure:

```typescript
interface ToolResult {
  data: unknown;       // provider-specific payload
  sourceUrls?: string[];  // for citation
}
```

---

## Browser Tool (`src/tools/browser/browser.ts`)

A Playwright-based tool that gives the agent full browser control: navigation, interaction, and content extraction. The agent uses the browser when JavaScript rendering or interactive navigation is required.

### Schema

```typescript
schema: z.object({
  action: z.enum(['open', 'navigate', 'snapshot', 'act', 'read', 'close']),
  url:       z.string().optional(),   // for 'open' / 'navigate'
  kind:      z.enum(['click', 'type', 'press', 'scroll']).optional(), // for 'act'
  ref:       z.string().optional(),   // element reference, e.g. 'e22'
  text:      z.string().optional(),   // for 'type'
  key:       z.string().optional(),   // for 'press' (e.g. 'Enter', 'Tab')
  direction: z.enum(['up', 'down']).optional(), // for 'scroll'
})
```

### Actions

| Action | Description | Returns |
|---|---|---|
| `open` | Open URL in a new tab | `{ url, title }` |
| `navigate` | Navigate current tab to URL | `{ url, title }` |
| `snapshot` | Get AI-optimised accessibility tree | Structured tree with `[ref=eN]` markers |
| `act` | Interact with an element (click, type, press, scroll) | Confirmation message |
| `read` | Extract full visible text content | Plain text |
| `close` | Close browser and free resources | Confirmation |

### Typical workflow

```
1. navigate(url)
     → confirms page loaded
2. snapshot()
     → returns accessibility tree with [ref=e22], [ref=e45], etc.
3. act(kind='click', ref='e22')
     → clicks the element with ref e22
4. snapshot()
     → updated accessibility tree after interaction
5. read()
     → full text content of current page
6. close()
     → free Playwright resources
```

### Accessibility tree snapshot

The `snapshot` action returns Playwright's `_snapshotForAI()` output — a compact tree of interactive and textual elements with unique `ref` identifiers. This is purpose-built for LLM reasoning:

```
page: "Apple Inc. - Investor Relations" [url=https://investor.apple.com]
  heading: "Quarterly Results" [ref=e1]
  link: "Q4 FY2024 Press Release" [ref=e22, url=/newsroom/2024/q4-results.pdf]
  link: "Q4 FY2024 10-Q" [ref=e23, url=/sec-filings/10-Q/2024-q4]
  button: "Download PDF" [ref=e45]
```

The agent is instructed: **never guess URLs** — only navigate to URLs that are explicitly visible in a snapshot.

### Singleton browser

The browser instance is a singleton managed by the tool module. It is created on the first `open` or `navigate` call and destroyed on `close`. This means:
- Fast subsequent actions (no browser restart overhead)
- The agent must call `close` when done to free resources
- Playwright launches Chromium in headless mode

### When to use browser vs web_fetch

| Scenario | Use |
|---|---|
| JavaScript-rendered page (SPA, dynamic content) | `browser` |
| Interactive navigation (click links, fill forms) | `browser` |
| Simple static HTML page | `web_fetch` |
| PDF or downloadable content | `browser` (navigate, then `read`) |

The system prompt explicitly guides the LLM: "Only use browser when you need JavaScript rendering or interactive navigation."

---

## Web Fetch Tool (`src/tools/fetch/web-fetch.ts`)

A lightweight alternative for plain HTTP content:

```typescript
schema: z.object({ url: z.string() })
```

Performs a simple `fetch(url)` and returns the text content. Does not execute JavaScript. Much faster and cheaper than launching a full browser. Used for static pages, APIs that return JSON/HTML directly, and news articles.
