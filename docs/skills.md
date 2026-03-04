# Skills

Skills are reusable, LLM-readable workflow definitions stored as `SKILL.md` files. They encode complex multi-step analytical processes — like DCF valuation — as structured Markdown that the agent follows at runtime.

---

## Why Skills?

Without skills, complex workflows would need to be embedded directly in the system prompt (inflating it for every query) or hard-coded in TypeScript. Skills solve both problems:

- **Lazy loading**: Skill instructions are only sent to the LLM when the skill is invoked.
- **User-overridable**: Users can override any built-in skill by placing a `SKILL.md` with the same name in `~/.dexter/skills/` or `./.dexter/skills/`.
- **Version-controlled workflows**: Changing a DCF methodology is a Markdown edit, not a code change.
- **Self-documenting**: The SKILL.md format is readable by both humans and machines.

---

## SKILL.md Format

Every skill file uses YAML frontmatter followed by Markdown instructions:

```markdown
---
name: dcf-valuation
description: Performs discounted cash flow (DCF) valuation analysis to estimate
             intrinsic value per share. Triggers when user asks for fair value,
             intrinsic value, DCF, valuation…
---

# DCF Valuation Skill

## Workflow Checklist
…
```

**Frontmatter fields**:

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✓ | Unique skill identifier (used as the `skill` argument) |
| `description` | string | ✓ | Shown in the system prompt; LLM uses this to decide when to invoke |

The Markdown body is the skill instructions — any valid Markdown. It can include tables, code blocks, checklists, and relative links to supporting files.

---

## Skill Sources and Override Precedence

Skills are discovered from three source tiers (lowest priority first):

```
1. builtin   — src/skills/  (shipped with Dexter)
2. user      — ~/.dexter/skills/  (user-global overrides)
3. project   — ./.dexter/skills/  (project-local overrides)
```

When two skills share the same `name`, the later source wins. This lets users customise the DCF methodology without forking the repository.

---

## Skill Loader (`src/skills/loader.ts`)

Parses a `SKILL.md` file using [`gray-matter`](https://github.com/jonschlinkert/gray-matter):

```typescript
export function parseSkillFile(content: string, path: string, source: SkillSource): Skill {
  const { data, content: instructions } = matter(content);
  return {
    name: data.name,
    description: data.description,
    path,
    source,
    instructions,  // Markdown body (everything after the frontmatter)
  };
}
```

---

## Skill Registry (`src/skills/registry.ts`)

`discoverSkills()` scans all three source directories for `SKILL.md` files and returns a list of `SkillMetadata` (name + description, no instructions):

```typescript
interface SkillMetadata {
  name: string;
  description: string;
  source: 'builtin' | 'user' | 'project';
}
```

This metadata is what gets injected into the system prompt — **not** the full instructions. Full instructions are only loaded on demand via `getSkill(name)`.

`buildSkillMetadataSection()` formats the metadata for the system prompt:

```
## Available Skills

- **dcf-valuation**: Performs discounted cash flow (DCF) valuation analysis…
```

---

## Skill Tool (`src/tools/skill.ts`)

The `skill` tool is what the LLM calls to retrieve skill instructions:

```typescript
schema: z.object({
  skill: z.string(),          // 'dcf-valuation'
  args:  z.string().optional(), // e.g. 'AAPL' (passed to the skill for context)
})
```

When invoked:
1. `getSkill(name)` loads the skill from disk (the full instructions).
2. Relative markdown links in the instructions are resolved to absolute file paths so the agent can call `read_file` on them.
3. Returns: `## Skill: {name}\n\n{instructions}`.

**Deduplication**: The tool executor checks `scratchpad.hasExecutedSkill(skillName)` before calling the tool. If the skill has already been executed in this query, the call is silently skipped. Each skill runs at most once per query.

---

## System Prompt Integration

When skills are available, the system prompt includes:

```
## Available Skills

- **dcf-valuation**: Performs discounted cash flow (DCF) valuation analysis…

## Skill Usage Policy

- Check if available skills can help complete the task more effectively
- When a skill is relevant, invoke it IMMEDIATELY as your first action
- Skills provide specialized workflows for complex tasks (e.g., DCF valuation)
- Do not invoke a skill that has already been invoked for the current query
```

The LLM is instructed to invoke relevant skills **immediately** as the first action. This ensures the workflow instructions are in context before the LLM starts gathering data.

---

## Built-in Skill: DCF Valuation (`src/skills/dcf/SKILL.md`)

The only built-in skill is a detailed DCF (Discounted Cash Flow) valuation workflow.

**Trigger keywords** (from description): fair value, intrinsic value, DCF, valuation, "what is X worth", price target, undervalued, overvalued.

### Workflow (8 steps)

```
Step 1: Gather financial data
  - Cash flow history (5 years)
  - Financial metrics snapshot (market cap, EV, FCF growth, ROIC, D/E)
  - Balance sheet (debt, cash, shares outstanding)
  - Analyst estimates (forward EPS for growth cross-validation)
  - Current price
  - Company facts (sector → for WACC lookup)

Step 2: Calculate FCF growth rate
  - 5-year FCF CAGR
  - Cross-validate with: FCF YoY growth, revenue growth, analyst EPS growth
  - Apply 10-20% haircut to CAGR
  - Cap at 15% (sustained higher growth is rare)

Step 3: Estimate WACC
  - Use sector from company facts → look up base WACC from sector-wacc.md
  - Default assumptions: risk-free 4%, ERP 5-6%, cost of debt ~4% after-tax
  - Apply debt-to-equity for capital structure weights
  - Reasonableness check: WACC should be 2-4% below ROIC

Step 4: Project 5-year FCF
  - Apply growth rate with 5% annual decay (competitive dynamics)
  - Terminal value: Gordon Growth Model with 2.5% terminal growth (GDP proxy)

Step 5: Calculate present value
  - Discount all FCFs → sum → Enterprise Value
  - EV - Net Debt = Equity Value
  - Equity Value / shares outstanding = Fair Value per Share

Step 6: Sensitivity analysis
  - 3×3 matrix: WACC (base ±1%) vs terminal growth (2.0%, 2.5%, 3.0%)

Step 7: Validate
  - Calculated EV within 30% of reported enterprise_value
  - Terminal value 50-80% of total EV
  - FCF/share × 15-25 as rough per-share sanity check

Step 8: Present results
  - Valuation summary (current price vs fair value, upside %)
  - Key inputs table (all assumptions + sources)
  - 5-year FCF projection table with PVs
  - 3×3 sensitivity matrix
  - Caveats (DCF limitations + company-specific risks)
```

### Supporting file: `sector-wacc.md`

`src/skills/dcf/sector-wacc.md` is a reference table mapping sectors to WACC ranges, adjustment factors, and notes. The skill instructions reference it with a relative markdown link:

```markdown
[sector-wacc.md](sector-wacc.md)
```

When the skill tool resolves this link to an absolute path, the agent can call `read_file` to retrieve the WACC table. This is a clean pattern for skills that need supporting data without hardcoding it in the instructions.

---

## Types (`src/skills/types.ts`)

```typescript
type SkillSource = 'builtin' | 'user' | 'project';

interface SkillMetadata {
  name: string;
  description: string;
  source: SkillSource;
}

interface Skill extends SkillMetadata {
  path: string;
  instructions: string;  // Markdown body after frontmatter
}
```

---

## Adding a New Skill

1. Create `src/skills/{slug}/SKILL.md` with the YAML frontmatter and workflow instructions.
2. Optionally add supporting reference files in the same directory (e.g., reference tables).
3. That's it — the registry discovers the skill automatically on next startup.

For user-specific or project-specific overrides:
- User: `~/.dexter/skills/{slug}/SKILL.md`
- Project: `./.dexter/skills/{slug}/SKILL.md`
