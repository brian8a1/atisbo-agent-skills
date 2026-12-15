---
name: backlog-brief
description: Load the context to work one Atisbo Backlog item — read its Solution document and its Opportunity's problem document first, then pull evidence, related documents, earlier attempts and Decisions only as the work needs them. Use when the user or the queue names a SEN reference, Opportunity, Solution, issue, branch or design task and the work is about to start, for a person or an agent.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Load the context for one Backlog item

Two documents carry the whole item: the **Solution document** (what will be done, what proves it, what was ruled out) and the Opportunity's **problem document** (what happens, in which cases, what is known and what is open). Read both before anything else. Everything else is pulled on demand, so you read what the work needs and nothing more.

## Procedure

1. Resolve a supplied `SEN-{n}`, UUID, title, issue or branch with `atisbo_lookup`. If nothing is supplied, read `mode=work_queue view=executable` and let the user or the queue choose; never take work silently.
2. **Read the two documents.** `atisbo_lookup mode=implementation_context solution_id=<id>` gives the Solution's problem, recorded decision (chosen approach, rejected alternatives, assumptions, constraints) and the coverage declaration template with the problem document's cases by id. The problem document: find it with `mode=knowledge` (scope claim) and read it with `mode=open ref=document://<id>`; it returns `problem_document` as data, its turn, and what the system already knows (counts, who is affected, earlier attempts, related Opportunities).
3. **Lead with what is already decided.** The hypothesis and success criteria, the alternatives that lost and why, the cases covered and the ones left out, and the Outcome of an earlier attempt when there is one. Someone who does not know what was rejected re-proposes it. When the item has no recorded expectation, say so: that is a question for a person, not a gap to fill.
4. **Pull the rest as the work needs it:**
   - the evidence behind a case: open a cited piece with `mode=open ref=snippet://<id>` (up to 10 at once with `refs`), or page the Opportunity with `mode=get depth=evidence`;
   - documents related to the Opportunity or the Solution: `mode=knowledge` with the scope and, for a topic, `query`; read one in full with `mode=open ref=document://<id>`;
   - related and similar Opportunities: `related_claims` in `mode=get`, or `mode=similar_claims`;
   - earlier attempts of the same problem: `mode=solutions` for the Opportunity;
   - what was decided and why: `mode=decisions`; open one with `ref=decision:<id>`.
5. Adapt what you report to the person in front of you: a product manager wants evidence, alternatives and open decisions; a designer wants the affected context, the observed behaviour and the constraints; an engineer wants the expected observable behaviour per case, constraints, prior decisions and risks.
6. If the user explicitly asks you to take an **Active** item, assign it with `atisbo_decide mode=update_solution` and post one start comment that opens with a plain sentence or two (technical detail under a `## Detalle técnico` heading at the end). Hand control back to the user's own tools and conventions; do not create `spec.md`, plans or branches because a brief was requested.

## Guardrails

- Never take Draft, In Review, Done, Canceled, snoozed or already-owned work without explicit authorization.
- Read the two documents before opening raw Signals; follow `snippet://` citations selectively.
- Label missing information as a question, not as a requirement.
- A hold or a dispatch is not part of reading. The brief is read-only.

**Before and after.** You read what `opportunity-discovery` and `solution-spec` wrote. The work then goes back through `handoff`, and `delivery-validation` checks it against the same cases.

## Result

Return a brief adapted to the role, with Atisbo references: the problem and its cases, what was decided and ruled out, what proves it, contradictions, the open questions and whose they are, and the item's current state and owner.
