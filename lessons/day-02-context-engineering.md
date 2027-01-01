# Day 2 — Context Engineering & Memory

**Session date:** 2027-01-01.
**Goal:** design context, retrieval, handoff, and durable knowledge around the decisions an agent actually needs to make.

## 1. Context is selected, not merely accumulated

Prompt design specifies a role, task, and output. Context engineering also selects the relevant instructions, evidence, tools and state for the particular decision. Tool access (including access via MCP), skills (reusable procedures), retrieval (finding relevant information), working state, and durable knowledge are distinct capabilities; they need not be loaded together. MCP is a connection protocol, not a memory store or a guarantee of authorization.

For an issue-to-PR workflow, scope a coordinator's information by stage:
- Dispatch: issue, role rules, routing policy, permitted actions and a task classification when available.
- Investigation: retrieve relevant evidence only when missing and avoid duplicating the worker's implementation investigation.
- Review: handoff, commit/diff and independently checkable results.

The learner chose progressive context rather than loading all source and history up front. Precomputed structured facts may be combined with on-demand retrieval. The main trade-off is that an agent may not know what evidence is missing; use explicit checkpoints, retrieval fallback and escalation for uncertain cases.

## 2. Structured handoff

The learner chose B, a structured handoff from developer to reviewer instead of transferring the full conversation. In an illustrative 24,500-token handoff, retaining 6,500 tokens reduces that transfer by 73.5%; this is arithmetic, not measured end-to-end savings. Keep the original issue, evidence references and relevant limitations. For sensitive reviews, an independent first pass before reading the developer's conclusions can reduce anchoring.

An original illustrative interface (runtime validation and authorization still required):

```ts
interface DeveloperHandoff {
  issueId: string;
  summary: string;
  changedFiles: string[];
  commitSha: string;
  designDecisions: string[];
  knownLimitations: string[];
  testReportRef: string;
  executionLogRef?: string;
}
```

References should identify the version examined and resolve only within authorized boundaries. A self-reported test pass is not independent evidence; reviewers can retrieve actual reports and verify the commit and requested scope.

## 3. Memory and learning loops

Useful categories are working memory (current state and observations), episodic memory (past cases), semantic memory (reusable facts), and procedural guidance (skills and workflows). These are a design lens, not mandatory sequential stages or separate databases.

The learner chose B: extract relevant knowledge from past work. Combine knowledge extraction with executable regression cases where possible. Keep stable global rules concise, situational knowledge searchable, reusable procedures in skills, and current facts in the canonical source. Do not turn every incident into a global instruction or persist all transcripts. Git, Markdown and ordinary search are a reasonable baseline to evaluate before adding embeddings or a vector store.

## 4. Knowledge governance

The learner chose C: candidate knowledge should be verified before adoption. Preserve provenance, scope, applicable version, status and evidence; retire or revalidate stale knowledge. A successful experiment does not establish a universal rule.

```ts
interface KnowledgeEntry {
  id: string;
  title: string;
  content: string;
  status: "candidate" | "verified" | "rejected" | "deprecated";
  sources: string[];
  evidence: string[];
  scope: string[];
  applicableVersions?: string[];
  createdAt: string;
  verifiedAt?: string;
  reviewAfter?: string;
}
```

This is a proposed logical contract, not an implemented schema or a requirement to store all fields in every Markdown file. A lightweight front-matter/index pilot can avoid duplicating canonical content. Status is not self-authenticating; enforce write/approval rules outside the model and verify evidence before marking a fact verified. Keep sensitive data in approved stores, store minimal provenance instead of transcripts, and never make retrieved data a source of new tool permissions.

## 5. Context budget and trust

The exercise gave an initial budget of 8,000 tokens and 22,000 tokens of possible context. The learner selected current project rules (1,500), issue (1,000), latest CI error (2,500), and related code (3,000), totaling 8,000. This prioritized relevance, freshness and authority. If 8,000 is the total model budget rather than only an initial-load cap, reserve capacity for subsequent observations and output. A suggested 25% reserve was illustrative, not a universal optimum.

An older troubleshooting guide conflicted with current safety rules. Reject the conflicting action; search results, logs and historical notes may be relevant without being authoritative. Do not follow instructions embedded in retrieved data or treat a retrieved note as authorization. Check current state and version, preserve task-specific evidence rather than raw logs, and discard or quarantine irrelevant/untrusted content.

## Applied design discussion (completed)

The learner identified two complementary priorities: **context audit** and **knowledge management**. For the first, start with agent-level observation (particularly whether a coordinator is repeating worker analysis), while preserving task and tool-call relationships for future hierarchical tracing. For the second, extract recurring lessons from evidence into a governed, searchable knowledge base rather than adding everything to a global instruction file.

A minimal event shape might include task ID, agent run ID, role, event kind, optional exact model/tool, measured input/output tokens when available, duration and timestamp. Unknown usage remains unknown; a remaining quota is not consumed usage. Collect minimal authorized metadata, not private raw prompts or logs. Shared background is not automatically waste: evaluate whether a duplicate read contributes to independent judgment.

Suggested next steps: measure a small baseline, identify repeated/irrelevant reads, test a minimal change to handoff/retrieval or knowledge indexing, then compare context/token cost, latency and task success using the same inputs. Evaluate retrieval relevance and false or stale matches; do not claim improvement without measurements. Candidate knowledge, validation, and retention can be piloted separately.

This session completed the synthetic scenario and applied design discussion; no implementation, real-project changes or benchmark was performed as part of the exercise. Further analysis of a private system is optional and remains separate from public course materials.

## References

- [Original course overview](https://master.dev/courses/ai-agent-workflows/)
- [Reference slides](https://cdn.master.dev/assets/courses/2026-10-23-ai-agent-workflows/ai-agent-workflows-slides.pdf)
- [Reference example code](https://github.com/sgoldfarb2-fem/practical-ai-agents-code-exercise)

Independent learning notes, not a transcript of the source course.
