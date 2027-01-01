# AI Agent Engineering — 7-Day Self-Study

A practical learning journey for experienced software engineers who want to move from using AI coding tools to designing, evaluating, and improving reliable agent systems.

## Learning goals

- Distinguish deterministic automation, LLM workflows, single agents, and multi-agent systems.
- Decide how tools, context, skills, retrieval, and memory should be organized.
- Choose orchestration patterns based on task complexity, risk, reliability, latency, and cost.
- Bound autonomous behavior with deterministic guardrails.
- Build repeatable evaluations and turn failures into regression cases.
- Apply the lessons to a personal engineering automation workflow.

## Resources

- [Practical AI Agent Workflows — Master.dev](https://master.dev/courses/ai-agent-workflows/) — Sabrina Goldfarb, GitHub Copilot team
- [Course slides (PDF)](https://cdn.master.dev/assets/courses/2026-10-23-ai-agent-workflows/ai-agent-workflows-slides.pdf)
- [Course example workflows (GitHub)](https://github.com/sgoldfarb2-fem/practical-ai-agents-code-exercise)

The reference repository contains 13 standalone JavaScript examples (5 workflows, 2 single-agent examples, 6 multi-agent examples) with scripted/mock LLM responses. They are useful for understanding control flow without an API key; they are not production agent implementations.

Full slide review: [curriculum review and learning gaps](docs/curriculum-review.md) — all 66 pages reviewed; the seven-day plan has been refined.

This is an independent, AI-assisted self-study plan and original learning notes, not an official Master.dev course or a reproduction of paid lessons. The linked slides and example code remain with their respective owners.

## Curriculum & progress

**2/7 lessons complete (29%) — Days 1–2 discussion and applied design exercises completed; Day 3 is next.**  
Target pace: 7 study sessions, approximately 5 hours total (self-paced).

| Day | Topic | Time | Practical exercise | Status |
|---|---|---:|---|---|
| 1 | [Agent Architecture Fundamentals](lessons/day-01-agent-architecture.md) | 35 min | Identify where code, workflows, and agents should own the control flow. | ✅ Completed |
| 2 | [Context Engineering & Memory](lessons/day-02-context-engineering.md) | 45 min | Design a trusted MCP/skills/retrieval and memory strategy with a context budget. | ✅ Completed |
| 3 | LLM-Powered Workflows | 40 min | Build a mock routing workflow with validation gates; compare parallel and evaluator/optimizer workflows. | ⏳ Next |
| 4 | Single-Agent Systems | 40 min | Compare ReAct and plan-and-execute; implement bounded action/retry loops, failure feedback and sandbox rules. | Not started |
| 5 | Multi-Agent Architecture | 45 min | Compare agent topologies including evaluator/optimizer; design typed handoffs, routing fallback and aggregation. | Not started |
| 6 | Agent Evaluation & Reliability | 45 min | Build 5–10 starter evals from sanitized failures; repeated trials, outcome/trajectory checks, pass@k, pass^k, latency and cost. | Not started |
| 7 | Capstone: Architecture Review | 50 min | Compare a baseline against an improved architecture; document measurements, risks and an incremental plan. | Not started |

See [study log](PROGRESS.md) for lesson outcomes, exercises, and next steps, and [curriculum review](docs/curriculum-review.md) for detailed acceptance checks.

## Resume in a new chat

Ask an AI tutor to read this repository's latest README, [AGENTS.md](AGENTS.md), [PROGRESS.md](PROGRESS.md), the previous lesson, and the [curriculum review](docs/curriculum-review.md). Continue at the next unfinished day. A fresh conversation is enough; no previous chat transcript is required.

Example prompt:

> 請讀取 https://github.com/konekoya/ai-agent-engineering-course 最新版本，依照 AGENTS.md、PROGRESS.md 與課程規劃，當我的老師，接續下一堂。用繁體中文、白話、實際工程情境，一次問一題並跟我討論。課程完成後更新 repo 的筆記和進度。

## How we study

1. Discuss core concepts and compare architectures.
2. Read a small relevant code example or design an original TypeScript example.
3. Apply the concept to a generic engineering automation case.
4. Answer scenario-based questions before reviewing trade-offs.
5. Complete a small exercise and record what was learned.

Each lesson should distinguish what is established from what is a design preference. Keep experiments small and use mocks before invoking real models.

## Capstone

Design a maintainable issue-to-PR pipeline with risk-based routing, deterministic checks, bounded agent autonomy, evidence-based review, and a feedback loop from failures into evaluation cases. Prefer the simplest architecture that meets the requirements; add complexity only when measured benefits justify it.
