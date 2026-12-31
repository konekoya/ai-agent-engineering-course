# Day 1 — Agent Architecture Fundamentals

**Duration:** planned 35 minutes.  
**Goal:** choose an architecture based on control ownership, flexibility, risk, reliability, and cost.

## 1. Who controls the next step?

| Layer | Control | Example |
|---|---|---|
| Traditional automation | Code | Run lint, check a CI result, format a file |
| LLM-powered workflow | Code defines control flow; LLM performs selected work | Classify an issue, validate the classification, route it |
| Single agent | LLM chooses next actions inside a bounded runtime | Investigate a bug, choose tools, run tests, adapt to observations |
| Multi-agent system | Multiple agent contexts and an explicit coordination mechanism | Delegate independent investigations or route to specialists |

The number of model calls is not what makes something an agent. A workflow can invoke an agent as one step; the higher-level orchestration can still be a workflow.

```mermaid
flowchart TD
    I[GitHub issue] --> F[Fetch metadata with code]
    F --> L[LLM classifies risk and complexity]
    L --> V[Validate structured result]
    V --> R{Route by policy}
    R -->|Low risk| A[Bounded implementation agent]
    R -->|High risk or uncertain| H[Human review]
    A --> C[Deterministic checks]
    C --> P[Draft PR or report failure]
```

## 2. Control flow examples

A workflow has a predefined control structure:

```ts
async function processIssue(issue: Issue) {
  const assessment = await classify(issue);
  const validated = validateAssessment(assessment);
  return routeByPolicy(validated, issue);
}
```

A single agent may choose different actions as observations arrive. In production, the runtime validates tool arguments and checks authorization independently of the model.

```ts
async function runAgent(context: Context, maxSteps: number) {
  for (let step = 0; step < maxSteps; step++) {
    const decision = await chooseAction(context);
    if (decision.type === "finish") {
      return { status: "completed", result: decision.result };
    }
    const action = validateAndAuthorize(decision);
    const result = await executeAllowedTool(action);
    context = appendObservation(context, result);
  }
  return { status: "step-limit-reached" };
}
```

These snippets are illustrative pseudocode with domain helpers omitted, not runnable production code.

## 3. Bounded autonomy

An agent may decide how to diagnose a failing test, but a runtime should enforce constraints such as retry limits, deadlines, tool authorization, and a budget. An instruction in a prompt is not a reliable enforcement mechanism.

For a maximum of three repair attempts, the final check must still run after the third repair:

```ts
const maxRepairs = 3;

for (let repairs = 0; repairs <= maxRepairs; repairs++) {
  const report = await runChecks();
  if (report.passed) return { status: "passed", repairs };

  if (repairs === maxRepairs) {
    return { status: "needs-human-review", report };
  }

  await boundedRepairAgent(report);
}
```

Production checks should distinguish a genuine test failure from unavailable infrastructure, enforce timeouts, and use an independently verifiable pass/fail signal.

## 4. Adaptive, risk-based routing

- Routine deterministic edits: prefer code, lint, existing tests, or an appropriate human review.
- Ordinary feature changes: a focused reviewer may be enough.
- Broad independent review concerns: parallel reviewers may be useful if their findings can be merged and verified.
- Security-sensitive changes: consider specialist review and human approval.

Risk is not synonymous with line count. A single-line authorization change may require more scrutiny than a large documentation edit.

Adding agents can introduce context duplication, coordination cost, inconsistent findings, and error propagation. Parallel execution can reduce wall-clock time but does not make model calls free; use measured evidence.

## 5. Architecture decision rule

Begin with the simplest architecture that meets the requirements:

1. Can deterministic code solve the task?
2. If not, is the process known in advance? Try a workflow.
3. If actions must adapt to observations, use a bounded agent.
4. If independent work or specialized contexts measurably improve outcomes, consider multiple agents.

Compare candidates using context size, reliability, latency, execution cost, and engineering effort. Routing errors, model correlation, test quality, and tool side effects also matter.

## Interactive scenarios

- Issue triage: selected a workflow. The top-level code owns the routing; a worker may be autonomous.
- Fix failed checks: selected autonomous retry behavior. Discussion introduced deterministic limits around model flexibility.
- Multiple review concerns: selected risk-based adaptive routing. A plan should account for classification errors and validate each result.

## Homework (pending)

Find one real AI-assisted engineering task where a deterministic script or fixed workflow could achieve the same quality with lower cost or complexity. Describe the inputs, decision points, failure behavior, and how to measure equivalence. Do not publish private repository identifiers, internal code, credentials, or confidential data.

## References

- [Original course overview](https://master.dev/courses/ai-agent-workflows/)
- [Reference slides](https://cdn.master.dev/assets/courses/2026-10-23-ai-agent-workflows/ai-agent-workflows-slides.pdf)
- [Reference example code](https://github.com/sgoldfarb2-fem/practical-ai-agents-code-exercise)

Independent lesson notes and original examples for this self-study plan; not a transcript of the source course.
