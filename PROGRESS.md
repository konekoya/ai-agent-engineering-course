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

### Next session

**Day 2 — Context Engineering & Memory (next, not started).** Read [Day 1 notes](lessons/day-01-agent-architecture.md) and the [curriculum acceptance check](docs/curriculum-review.md). Begin with the practical coordinator-context question: what information should a Lead see at dispatch, during work, and at review? Distinguish tool access (including MCP), skills, retrieval, working memory and durable knowledge; discuss trust and permissions, context budgeting and retention. Use a synthetic issue-to-PR example, ask one scenario question at a time, and wait for the learner's answer. Use the learner's own automation system as a read-only case only if access and permission are available; otherwise use sanitized examples. No additional Day 1 homework is required.

## Ongoing log

Add a dated entry for each completed session. Record the actual discussion, exercises, decisions, unresolved questions, and next action. Mark subsequent lessons complete only after they have been studied, not simply planned.
