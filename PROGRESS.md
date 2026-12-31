# Learning Progress

Course status: in progress. The [README](README.md#curriculum--progress) is the canonical lesson checklist; this file records session outcomes.

## 2026-12-31 — Day 1: Agent Architecture Fundamentals

**Status:** Lesson discussion complete; take-home exercise pending.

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
- [ ] Homework: find one existing AI-assisted task that could be replaced by a script or LLM workflow without reducing quality.

### Next session

**Day 2 — Context Engineering & Memory.** Discuss tools, MCP, skills, retrieval, working memory and long-term knowledge. Design a context-loading strategy that avoids injecting unnecessary information.

## Ongoing log

Add a dated entry for each completed session. Record the actual discussion, exercises, decisions, unresolved questions, and next action. Mark subsequent lessons complete only after they have been studied, not simply planned.
