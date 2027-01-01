# Learning Progress

Course status: in progress. The [README](README.md#curriculum--progress) is the canonical lesson checklist; this file records session outcomes.

## 2026-12-31 — Day 1: Agent Architecture Fundamentals

**Status:** Complete — original scenario discussion and applied design exercise finished. No implementation or benchmark was performed.

[Lesson notes](lessons/day-01-agent-architecture.md)

### Scenario questions

| Question | Selected answer | Learning takeaway |
|---|---|---|
| Daily GitHub issue triage and assignment | B — LLM Workflow | A fixed orchestration layer can route to an autonomous worker without itself becoming an agent. |
| Automatically fix failed checks, with a retry limit | B — Agent controls retries | Flexible diagnosis is valuable; the runtime should still enforce hard limits. Bounded autonomy combines both. |
| Review security, quality, and performance on one PR | D — Adaptive selection | Risk and task complexity determine which reviewers are worthwhile; a more complex system must justify its cost. |

### Completed in the session

- [x] Differentiate code, workflows, single agents, and multi-agent systems.
- [x] Discuss control ownership and deterministic vs. non-deterministic behavior.
- [x] Compare hybrid architectures and bounded autonomy.
- [x] Discuss adaptive risk-based routing and cost/reliability trade-offs.
- [x] Applied design exercise: identify deterministic validation and status-monitoring opportunities; discuss gate states, failure behavior and how to test equivalence.
- [x] Discuss model routing from trusted labels plus assessment for uncertain cases, escalation with evidence-preserving handoff, and coordinator responsibility boundaries.

### Applied discussion results

- Issue-to-PR workflow: chose B, a hybrid script + agent approach.
- Model choice: chose B, deterministic label-based routing; refined the design to use an agent only when classification is missing, stale or uncertain.
- Escalation: chose C, reassess and preserve prior findings before upgrading or handing off; diagnose the blocker first.
- Coordinator cost: proposed investigating work outside the Lead role before adjusting collaboration. Agreed to assess duplicate work, context size, interaction frequency and outcome quality before optimizing.
- See the [applied exercise and proposed evaluation](lessons/day-01-agent-architecture.md#homework-completed-through-design-discussion). No private project identifiers or internals are published; no changes to the real automation system were requested or made.

### Next session (completed on 2027-01-01)

**Day 2 — Context Engineering & Memory (completed; see below).** Read [Day 1 notes](lessons/day-01-agent-architecture.md) and the [curriculum acceptance check](docs/curriculum-review.md). Begin with the practical coordinator-context question: what information should a Lead see at dispatch, during work, and at review? Distinguish tool access (including MCP), skills, retrieval, working memory and durable knowledge; discuss trust and permissions, context budgeting and retention. Use a synthetic issue-to-PR example, ask one scenario question at a time, and wait for the learner's answer. Use the learner's own automation system as a read-only case only if access and permission are available; otherwise use sanitized examples. No additional Day 1 homework is required.

## 2027-01-01 — Day 2: Context Engineering & Memory

**Status:** Complete — scenario discussion and applied design exercise finished. No implementation or benchmark was performed.

[Lesson notes](lessons/day-02-context-engineering.md)

| Question | Selected answer | Learning takeaway |
|---|---|---|
| Coordinator context | B — Progressive | Load by decision stage, combine with structured facts and retrieve when necessary. |
| Developer-to-reviewer handoff | B — Structured | Evidence references, scope and limitations beat undifferentiated conversation history; retain independent review for sensitive changes. |
| Memory | B — Knowledge extraction | Verify reusable knowledge and convert suitable failures into deterministic regression tests. |
| Knowledge governance | C — Staged verification | Candidate, evidence, scope, status and review; do not allow agent conclusions to silently become authoritative rules. |
| Context budget | Current rules + issue + current CI + related code (8,000 tokens) | Prioritize relevance, freshness and authority; distinguish initial load from total budget, reserve space if needed, and reject conflicting historical instructions. |

### Applied discussion

- [x] Distinguish tools/MCP, procedural guidance, retrieval, and working/durable memory.
- [x] Select necessary context on a synthetic task; discuss conflict, authority, permissions, and what to retain versus discard.
- [x] Design a structured handoff with checkable evidence references.
- [x] Discuss candidate knowledge, provenance, scope, version, validation and retirement.
- [x] Identify context audit and knowledge management as complementary priorities; start with agent-level observation while designing task/agent/tool-call correlation.

Optional follow-up: evaluate current context use and an incremental metadata/index pilot on authorized non-public knowledge. No private identifiers or data are included here; no implementation, performance claim or additional mandatory homework.

### Next session

**Day 3 — LLM-Powered Workflows (next, not started).** Read the Day 2 notes, this log, README, and the Day 3 acceptance check. Start with a synthetic issue classification and routing task: when should the runtime reject an apparently valid model recommendation, and what safe fallback should it choose? Implement a small mock classifier/validator with deterministic gates and negative tests; compare parallel task splitting vs. redundant attempts and a bounded evaluator/optimizer. Ask one scenario question at a time. No paid model call is required.

## Ongoing log

Add a dated entry for each completed session. Record the actual discussion, exercises, decisions, unresolved questions, and next action. Mark subsequent lessons complete only after they have been studied, not simply planned.
