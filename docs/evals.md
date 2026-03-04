# Evals

The evaluation system tests Dexter's accuracy on a dataset of financial questions using LangSmith for run tracking and an LLM-as-judge scoring methodology.

---

## Running Evals

```bash
# Run on all questions in the dataset
bun run src/evals/run.ts

# Run on a random sample of 10 questions (faster, for development)
bun run src/evals/run.ts --sample 10
```

Requires `LANGSMITH_API_KEY`, `LANGSMITH_TRACING=true`, and `OPENAI_API_KEY` (for the judge model).

---

## Dataset (`src/evals/dataset/finance_agent.csv`)

The dataset is a CSV file with two columns:

```csv
question,answer
"What is Apple's current P/E ratio?","Apple's P/E ratio is approximately 28×"
"What was Microsoft's revenue in FY2024?","Microsoft's FY2024 revenue was $245.1B"
…
```

Multi-line fields are supported (RFC 4180 compliant CSV parser is implemented inline).

---

## Architecture

### `target()` — The Agent Under Test

```typescript
async function target(inputs: { question: string }): Promise<{ answer: string }> {
  const agent = await Agent.create({ model: 'gpt-5.2', maxIterations: 10 });
  let answer = '';
  for await (const event of agent.run(inputs.question)) {
    if (event.type === 'done') answer = event.answer;
  }
  return { answer };
}
```

Each question gets a **fresh `Agent` instance** with no conversation history. This ensures clean, independent test cases.

### `correctnessEvaluator()` — LLM-as-Judge

Scores each answer as 0 or 1 using a structured LLM call:

```typescript
const EvaluatorOutputSchema = z.object({
  score:   z.number().min(0).max(1),
  comment: z.string(),
});

// Judge model: gpt-5.2 with structured output
const structuredLlm = llm.withStructuredOutput(EvaluatorOutputSchema);
```

The judge is instructed to award a score of 1 if the actual answer conveys the same key information as the expected answer — minor wording differences and additional context are acceptable.

```typescript
interface EvaluationResult {
  key:     'correctness';
  score:   0 | 1;
  comment: string;   // explanation of the score
}
```

### LangSmith Integration

For each question, the eval runner:
1. Creates (or reuses) a LangSmith dataset with the question/answer pairs.
2. Runs the agent and evaluator.
3. Logs the run to LangSmith via `client.createRun()` with the score and comment attached.

Full run history is accessible in the LangSmith UI at `LANGSMITH_ENDPOINT`.

**Dataset naming**:
- Full run: `dexter-finance-eval` (stable name — reuses existing dataset)
- Sampled run: `dexter-finance-eval-sample-{N}-{timestamp}` (new dataset each time)

---

## Eval UI Components (`src/evals/components/`)

The eval runner has its own real-time terminal UI built with the same `pi-tui` framework as the main CLI.

### Progress Events

The eval runner is an `AsyncGenerator<EvalProgressEvent>`:

```typescript
type EvalProgressEvent =
  | { type: 'init';          total: number; datasetName: string }
  | { type: 'question_start'; question: string }
  | { type: 'question_end';   question: string; score: number; comment: string }
  | { type: 'complete';       experimentName: string }
```

### UI Components

| Component | Description |
|---|---|
| `EvalApp` | Root component, manages state machine |
| `EvalProgress` | Progress bar: `[===------] 3/10 questions (30%)` |
| `EvalCurrentQuestion` | Currently-running question with spinner |
| `EvalStats` | Running accuracy percentage, average tokens, elapsed time |
| `EvalRecentResults` | Last N results with ✓/✗ and the judge's comment |

---

## Sampling

When `--sample N` is passed, the dataset is **shuffled** (Fisher-Yates algorithm) before taking the first N items. This ensures a representative random sample rather than always taking the first N rows.

```typescript
function shuffleArray<T>(array: T[]): T[] {
  const shuffled = [...array];
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
  }
  return shuffled;
}
```

---

## Eval vs. Unit Tests

The eval system is separate from the unit test suite (`bun test`).

| System | Purpose | Command |
|---|---|---|
| `bun test` | Unit tests for utility logic (cache, config, etc.) | `bun test` |
| Evals | End-to-end accuracy measurement on real financial questions | `bun run src/evals/run.ts` |

Evals require real API keys and make live network calls. Unit tests are fully offline and mock all external dependencies.
