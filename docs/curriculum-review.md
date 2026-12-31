# Curriculum Review — PDF Coverage & Learning Gaps

Review date: 2026-12-31. The linked [reference slides](https://cdn.master.dev/assets/courses/2026-10-23-ai-agent-workflows/ai-agent-workflows-slides.pdf) contain 66 pages; the text and diagrams have been reviewed. The 13 reference scripts were inspected previously. This document records changes to our independent learning plan, not a slide-by-slide transcription or substitute for the paid videos.

## Decision

Keep the seven-session, roughly five-hour baseline. The course already covers the major architectural categories. Refine the practical exercises and acceptance criteria rather than adding another day. Optional deeper work can continue after the course. At the time of review, Day 1 discussion was complete with homework pending. The subsequent applied design exercise is now complete; see [PROGRESS.md](../PROGRESS.md) for current status.

## Gaps and planned improvements

| Session | Reference pages | What to strengthen | Practical acceptance check |
|---|---|---|---|
| Day 1 | 2, 19, 30, 40, 66 | Use context, reliability and total cost as a design scorecard. Treat the control-flow taxonomy as a useful model, not a universal definition. | Justify why a routine task should use code, a workflow or an agent, and identify escalation criteria. |
| Day 2 | 7–14 | Separate live tool access (including MCP), reusable procedural guidance (skills), retrieval, and persisted state. Add trust, tool permissions, retrieval quality, context budgeting and memory retention. | On a synthetic task, select necessary context, reject irrelevant or untrusted content, and explain what to persist versus discard. |
| Day 3 | 18–30 | Make gates and failure behavior explicit. Compare task splitting with redundant attempts; distinguish a dynamically planned set of fixed workflow steps from autonomous worker agents. Include a bounded evaluator/optimizer workflow. | Implement a mock classifier and validator with a safe fallback; trace the call path and verify that invalid outputs do not proceed. Compare the marginal cost of a separate evaluation step. |
| Day 4 | 15–17, 31–40 | Compare incremental action selection with planning ahead; distinguish self-critique from learning from observed failures; discuss code execution as an action interface and sandbox boundaries. | Run a mock agent with an invalid tool request, a failed tool result and an explicit stopping limit. Demonstrate that the runtime, not the prompt, enforces those limits. |
| Day 5 | 41–60 | Compare fixed chains, parallel independent tasks, redundant reviewers, supervisors, dispatchers, evaluator/optimizer pairs and peer handoffs. Design concise typed handoffs, isolated context, a merge policy and coordinator failure handling. | Choose a topology for a synthetic PR, record the alternative, and trace one route-selection failure and one failed worker. |
| Day 6 | 61–64 | Evaluate both final outcome and important observable behavior, without requiring an arbitrary exact tool sequence. Run repeated trials and distinguish one successful attempt from consistent success. Add positive and negative cases, budget and latency measurement. | Create five to ten starter cases and a repeatable runner with clear assertions; plan to grow toward 20–50 realistic cases. Mocks prove runtime behavior, not actual model reliability. |
| Day 7 | 2, 62–66 | Compare the simplest baseline against the proposed architecture using the same inputs and acceptance criteria. Include operational constraints and a rollback path. | Produce a decision record with evidence, unresolved risks and an incremental improvement plan; label unmeasured quantities as hypotheses. |

## Three distinctions worth retaining

### A. Orchestration topology is not the same as autonomy

A fixed sequence can contain autonomous agents; a model can also produce a task list for ordinary function calls without controlling an open-ended runtime. Decide which component owns routing, replanning, handoff and stopping. Do not infer agency from the name of a prompt or the number of calls.

### B. More reflection, retrieval, or agents does not guarantee a better result

A focused context may help, but retrieval can miss evidence or retrieve unsafe instructions. Repeated critique may reinforce errors. Several reviewers using the same model and evidence can make correlated mistakes. Treat the architecture's expected trade-offs as hypotheses and measure them; avoid declaring a cost or accuracy ranking to be universally true.

### C. Repeated success and isolated success measure different things

For example, consider an illustrative task with independent trials and an assumed per-attempt success probability of 80%. In three trials, the probability of at least one success is 1 - 0.2^3 = 99.2%; the probability that all three succeed is 0.8^3 = 51.2%. The first is the motivation for pass@3; the second for pass^3. Real agent runs may be correlated, so evaluate repeated trials empirically rather than assuming independence. Track the distribution of costs and latency as well as outcomes.

For engineering automation, use executable checks where possible. A model-generated claim that tests passed is not evidence that the tests ran. For trajectory checks, assert important properties (for example, no unauthorized write and no claim of a passing test without evidence) rather than insisting on one exact order of read-only actions.

## Additional engineering practices for our own exercises

These are our extensions, not claims that the reference slides provide production implementations:

- Validate model output against explicit schemas and enforce policy outside the model.
- Start with mocked tools; introduce real, authorized tools only when needed.
- Limit total calls, execution time, concurrency, retries and permitted side effects. Check failures after the final repair attempt too.
- Log minimal structured events and measure task completion, refusal/error handling, context usage and cost. Avoid recording sensitive inputs.
- Keep evaluation fixtures synthetic or sanitized; never publish private incidents, project identifiers, logs or credentials.
- Separate exploratory runs from regression baselines. Compare changes under matched test conditions.

## Assessment

The existing seven-day progression is appropriate. No additional mandatory session is required. Course coverage has been expanded in the README and the detailed checks above; only the actual lesson discussion and exercises should change the completion status.

See [curriculum and progress](../README.md#curriculum--progress).
