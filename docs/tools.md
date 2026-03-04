# Tools

Dexter exposes a set of tools that the LLM can call. This document covers the tool registry, all available tools, how tools are conditionally included, the executor's approval and limit logic, and how to add a new tool.

---

## Tool Registry (`src/tools/registry.ts`)

### Data structure

```typescript
interface RegisteredTool {
  name: string;        // Must match tool.name
  tool: StructuredToolInterface;
  description: string; // Rich prompt guidance injected into system prompt
}
```

### Assembly

`getToolRegistry(model)` builds the active tool list at agent creation. Always-included tools:

| Tool name | Source | Always included |
|---|---|---|
| `financial_search` | `finance/financial-search.ts` | ✓ |
| `financial_metrics` | `finance/financial-metrics.ts` | ✓ |
| `read_filings` | `finance/read-filings.ts` | ✓ |
| `web_fetch` | `fetch/web-fetch.ts` | ✓ |
| `browser` | `browser/browser.ts` | ✓ |
| `read_file` | `filesystem/read-file.ts` | ✓ |
| `write_file` | `filesystem/write-file.ts` | ✓ |
| `edit_file` | `filesystem/edit-file.ts` | ✓ |

Conditionally included tools:

| Tool name | Condition |
|---|---|
| `web_search` (Exa) | `EXASEARCH_API_KEY` is set |
| `web_search` (Perplexity) | `PERPLEXITY_API_KEY` is set (and Exa is not) |
| `web_search` (Tavily) | `TAVILY_API_KEY` is set (and neither Exa nor Perplexity is) |
| `skill` | At least one `SKILL.md` file is discoverable |

The `web_search` tool is registered under the same name regardless of which provider backs it, so the LLM prompt and the system prompt description never change.

### Tool descriptions in system prompt

```typescript
buildToolDescriptions(model): string
// Returns: "### financial_search\n\n{richDescription}\n\n### browser\n\n…"
```

Each `RegisteredTool.description` is a multi-paragraph string that tells the LLM **when to use** the tool, **when NOT to use** it, and any important caveats. These descriptions live in `src/tools/descriptions/` or inline in the tool file as exported constants (e.g., `FINANCIAL_SEARCH_DESCRIPTION`).

---

## Financial Tools

Detailed coverage is in [finance-tools.md](./finance-tools.md). In brief:

| Tool | Purpose |
|---|---|
| `financial_search` | Natural-language meta-tool that routes to specialised sub-tools |
| `financial_metrics` | Direct metric snapshot (market cap, P/E, ROIC, …) |
| `read_filings` | Retrieve SEC filing sections (10-K, 10-Q, 8-K) |

---

## Web Search Tool (`src/tools/search/`)

Covered in detail in [search-browser.md](./search-browser.md).

Provider precedence: **Exa → Perplexity → Tavily**. All three are registered under the name `web_search` so the LLM always sees the same interface.

---

## Browser Tool (`src/tools/browser/`)

Covered in detail in [search-browser.md](./search-browser.md).

Playwright-based tool with actions: `open`, `navigate`, `snapshot`, `act`, `read`, `close`.

---

## Web Fetch Tool (`src/tools/fetch/web-fetch.ts`)

Lightweight alternative to the full browser for plain HTTP pages:

```typescript
schema: z.object({ url: z.string() })
// Fetches the URL, extracts text content, returns it trimmed.
// Does NOT execute JavaScript; use browser for SPAs.
```

---

## Filesystem Tools (`src/tools/filesystem/`)

Three tools for file I/O:

| Tool | Schema | Notes |
|---|---|---|
| `read_file` | `{ path: string }` | Reads and returns file content |
| `write_file` | `{ path: string, content: string }` | Creates or overwrites a file. **Requires user approval.** |
| `edit_file` | `{ path: string, old_str: string, new_str: string }` | Exact-string replacement. **Requires user approval.** |

`write_file` and `edit_file` go through the **Tool Approval Flow** (see below) before executing.

---

## Skill Tool (`src/tools/skill.ts`)

```typescript
schema: z.object({
  skill: z.string(),  // skill name, e.g. 'dcf-valuation'
  args:  z.string().optional(),
})
```

When invoked, the tool:
1. Looks up the skill by name via `getSkill(name)`.
2. Resolves any relative markdown links in the instructions to absolute file paths (so the LLM can call `read_file` on them).
3. Returns the full skill instructions as a string.

The skill tool is **deduplicated** — if the same skill has already been executed in this query (checked via `scratchpad.hasExecutedSkill`), the executor silently skips it.

---

## Tool Executor (`src/agent/tool-executor.ts`)

`AgentToolExecutor.executeAll(aiMessage, ctx)` processes all tool calls from a single LLM response:

### 1. Skill deduplication
```typescript
if (toolName === 'skill' && ctx.scratchpad.hasExecutedSkill(args.skill)) {
  continue; // silent skip
}
```

### 2. Tool Approval Flow

Sensitive tools (`write_file`, `edit_file`) require explicit user consent:

```
if toolName in sensitiveTools:
  if toolName not in ctx.sessionApprovedTools:
    yield ToolApprovalEvent
    decision = await requestToolApproval({ tool, args })
    
    if decision === 'allow-session':
      ctx.sessionApprovedTools.add(toolName)
      proceed
    elif decision === 'allow-once':
      proceed (no session approval recorded)
    elif decision === 'deny':
      yield ToolDeniedEvent
      ABORT THE ENTIRE RUN
```

`ApprovalDecision` type:

```typescript
type ApprovalDecision = 'allow-once' | 'allow-session' | 'deny';
```

Session approval persists across multiple queries in the same CLI session (via a shared `Set<string>` in the controller), so the user is only prompted once.

### 3. Soft limit check

```typescript
const { allowed, warning } = ctx.scratchpad.canCallTool(toolName, queryArg);
if (warning) yield { type: 'tool_limit', tool: toolName, warning, blocked: false };
// Execution always continues regardless of warning
```

### 4. Execution

```typescript
yield { type: 'tool_start', tool: toolName, args }
const result = await tool.invoke(args, { signal: ctx.signal })
yield { type: 'tool_end', tool: toolName, args, result, duration }
```

On error:
```typescript
yield { type: 'tool_error', tool: toolName, error: message }
// Error message is still added to the scratchpad so the LLM can reason about the failure
```

### Progress channel

Tools that run sub-agents (e.g., `financial_search`) receive a `ProgressChannel` they can write status messages to. The executor reads from the channel and forwards them as `ToolProgressEvent`.

---

## Adding a New Tool

1. Create your tool in `src/tools/{category}/my-tool.ts` as a `DynamicStructuredTool`.
2. Export a `MY_TOOL_DESCRIPTION` constant — the rich multi-paragraph description.
3. Import and add an entry to `getToolRegistry()` in `src/tools/registry.ts`.
4. If the tool requires an API key, gate its inclusion with an `if (process.env.MY_API_KEY)` check.
5. Add the env var to `src/utils/env.ts` and `env.example`.
