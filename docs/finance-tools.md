# Finance Tools

Dexter ships three high-level financial tools visible to the LLM (`financial_search`, `financial_metrics`, `read_filings`), each of which internally uses a set of specialised sub-tools. All financial data comes from the [Financial Datasets API](https://financialdatasets.ai).

---

## Tool Overview

| Tool name | LLM-visible | Purpose |
|---|---|---|
| `financial_search` | ✓ | Natural-language routing to any finance sub-tool |
| `financial_metrics` | ✓ | Direct metric snapshot for one or more tickers |
| `read_filings` | ✓ | Retrieve sections of SEC filings |

---

## `financial_search` (`src/tools/finance/financial-search.ts`)

### Purpose

A **meta-tool** that accepts a natural-language query and internally decides which sub-tool(s) to call. The LLM uses `financial_search` for almost all financial data needs rather than calling sub-tools directly.

### Architecture

```
financial_search("Apple annual revenue last 3 years")
        │
        ▼
  Router LLM (fast model: e.g. gpt-4.1, claude-haiku)
        │
        ├─ Selects: get_income_statements(ticker='AAPL', period='annual', limit=3)
        │
        └─ Returns formatted result to the main agent
```

The router LLM is instantiated with `getChatModel(getFastModel(provider, model))` — a cheaper/faster model than the user's primary model. This keeps routing costs low while the primary model focuses on reasoning.

**Progress events**: The router LLM uses streaming, and status messages are sent through `ProgressChannel` so the CLI can display sub-agent progress in real time.

### Sub-tools available to the router

| Sub-tool | Description |
|---|---|
| `get_stock_price` | Real-time price, market cap, change %, volume |
| `get_crypto_price_snapshot` | Cryptocurrency price snapshot |
| `get_crypto_prices` | Historical crypto prices |
| `get_income_statements` | Revenue, gross profit, net income, EPS |
| `get_balance_sheets` | Assets, liabilities, equity, cash |
| `get_cash_flow_statements` | Operating CF, CapEx, free cash flow |
| `get_all_financial_statements` | All three statements in one call |
| `get_key_ratios` | P/E, PEG, P/B, debt-to-equity, ROI, dividend yield |
| `get_analyst_estimates` | Forward EPS, revenue estimates, price targets |
| `get_company_news` | Recent news headlines and summaries |
| `get_insider_trades` | Insider buy/sell transactions |
| `get_segmented_revenues` | Revenue breakdown by product/geography segment |

---

## `financial_metrics` (`src/tools/finance/financial-metrics.ts`)

Direct access to key financial metrics without routing overhead. Useful for quick snapshots.

```typescript
schema: z.object({
  ticker: z.string(),
  metrics: z.array(z.string()).optional(), // filter to specific metrics
})
```

Returns: market cap, enterprise value, P/E, forward P/E, PEG, price-to-book, price-to-sales, EV/EBITDA, gross margin, operating margin, net margin, ROE, ROA, ROIC, current ratio, debt-to-equity, dividend yield, free cash flow, revenue growth, EPS, beta, and more.

---

## `read_filings` (`src/tools/finance/read-filings.ts`)

Fetches specific sections from SEC filings.

```typescript
schema: z.object({
  ticker: z.string(),
  form_type: z.enum(['10-K', '10-Q', '8-K', 'DEF 14A', ...]),
  section: z.string().optional(),  // e.g., 'risk_factors', 'mda', 'financials'
  limit: z.number().optional(),    // number of filings to retrieve
})
```

Returns the text of the requested section. Used for qualitative analysis (management discussion, risk factors, etc.).

---

## Individual Sub-Tools

### `get_stock_price` (`src/tools/finance/stock-price.ts`)

```typescript
schema: { ticker: string }
returns: {
  ticker, provider, regular_market_price, regular_market_change,
  regular_market_change_percent, market_cap, shares_outstanding,
  currency, market_state, regular_market_time, regular_market_volume
}
```

**Data source**: Yahoo Finance via Financial Datasets API. Falls back to `web_search` if the API doesn't have data.

### `get_income_statements` / `get_balance_sheets` / `get_cash_flow_statements`

```typescript
schema: {
  ticker: string,
  period: 'annual' | 'quarterly' | 'ttm',
  limit: number,
  // Optional date filters:
  report_period_gt?: string,   // greater than (exclusive), e.g. '2022-12-31'
  report_period_gte?: string,  // greater than or equal
  report_period_lt?: string,
  report_period_lte?: string,
}
```

Returns an array of financial statement objects, ordered most-recent first.

### `get_all_financial_statements`

Calls income statement, balance sheet, and cash flow statement APIs simultaneously and returns all three. Useful when the router determines that multiple statement types are needed.

### `get_key_ratios`

```typescript
schema: { ticker: string, limit: number }
returns: [
  { period, p_e_ratio, peg_ratio, price_to_book, price_to_sales,
    ev_to_ebitda, debt_to_equity, return_on_equity, dividend_yield, ... }
]
```

### `get_analyst_estimates`

```typescript
schema: { ticker: string, limit: number }
returns: [
  { fiscal_year, estimated_revenue, estimated_eps,
    price_target_high, price_target_low, price_target_mean,
    consensus_rating, number_of_analysts }
]
```

### `get_company_news`

```typescript
schema: { ticker: string, limit: number }
returns: [
  { title, published_at, source, url, summary }
]
```

### `get_insider_trades` (`src/tools/finance/insider_trades.ts`)

```typescript
schema: { ticker: string, limit: number }
returns: [
  { filed_at, trade_date, name, title, transaction_type,
    shares, price_per_share, value, shares_owned_after }
]
```

### `get_segmented_revenues` (`src/tools/finance/segments.ts`)

```typescript
schema: { ticker: string, period: 'annual' | 'quarterly', limit: number }
returns: revenue breakdown by product line / geographic segment
```

### `get_crypto_price_snapshot` / `get_crypto_prices` (`src/tools/finance/crypto.ts`)

Cryptocurrency data endpoints. Same pattern as stock tools.

---

## Financial Datasets API Client (`src/tools/finance/api.ts`)

All sub-tools call through a single API client function:

```typescript
async function callApi(
  endpoint: string,
  params: Record<string, string | number | string[] | undefined>,
  options?: { cacheable?: boolean }
): Promise<{ data: Record<string, unknown>; url: string }>
```

**Authentication**: `x-api-key: ${FINANCIAL_DATASETS_API_KEY}` header.

**Base URL**: `https://api.financialdatasets.ai`

**Caching**: All calls are marked `cacheable: true`. See [caching-tokens.md](./caching-tokens.md) for details.

**Field stripping**: Before returning data to the LLM, several redundant fields are removed to save tokens:
- `accession_number` (SEC filing ID — irrelevant to reasoning)
- `currency` (typically USD — implied)
- `period` (already known from the query)
- Similar boilerplate fields

This can reduce response size by 20–30% for large statement datasets.

---

## Data Schema Examples

### Income Statement

```json
{
  "ticker": "AAPL",
  "report_period": "2024-09-28",
  "period": "annual",
  "revenue": 391035000000,
  "cost_of_revenue": 210352000000,
  "gross_profit": 180683000000,
  "operating_income": 123216000000,
  "net_income": 93736000000,
  "eps_diluted": 6.11,
  "shares_outstanding_diluted": 15343783000
}
```

### Balance Sheet

```json
{
  "ticker": "AAPL",
  "report_period": "2024-09-28",
  "total_assets": 364980000000,
  "total_liabilities": 308030000000,
  "total_equity": 56950000000,
  "cash_and_equivalents": 29943000000,
  "total_debt": 101304000000
}
```

### Cash Flow Statement

```json
{
  "ticker": "AAPL",
  "report_period": "2024-09-28",
  "net_cash_flow_from_operations": 118254000000,
  "capital_expenditure": -9447000000,
  "free_cash_flow": 108807000000,
  "dividends_paid": -15234000000,
  "stock_repurchases": -94949000000
}
```

---

## Company News and Real-Time Data

Company news is not cached (it changes frequently). Stock prices are fetched live from Yahoo Finance. All other financial statement data is historical and cached indefinitely — once a quarterly or annual report is published, the numbers do not change.
