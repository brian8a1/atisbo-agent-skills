---
name: solution-spec
description: Complete a draft Atisbo Solution from its Opportunity's problem document — a response that covers each case by id or leaves it out with a reason, the hypothesis, one success criterion per covered case, the alternatives ruled out, and the coverage declared. Use when the queue says write_brief, when a Solution sits in Draft with no brief, or when an Opportunity's problem document has just become complete and a Solution must follow.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Complete the Solution from the problem document

The problem document says what happens and in which cases. The Solution answers it case by case. Coverage is how Atisbo makes that answer checkable: no case of the problem disappears silently, and no case is claimed without a criterion that proves it.

## Procedure

1. Read both sides first. `atisbo_lookup mode=implementation_context solution_id=<id>` gives the problem, the evidence, the recorded decision and the coverage declaration template, which lists the problem document's cases **by id**. Then open the problem document: find it with `mode=knowledge` (scope claim) and read it with `mode=open ref=document://<id>`.
2. **Stop if the problem is not understood.** If the Opportunity's problem document is missing, in the earlier form, or not complete (`problem_turn` is not `complete`), do not spec on top of it: the product may refuse the call or may accept it, and either way the criteria would answer a problem nobody wrote down. Go to `opportunity-discovery` first. Note that `document_id` in `implementation_context` is the Solution's own document, not the problem document.
3. **Check the premise is still true.** Earlier attempts and later Decisions may have fixed part of it (`mode=get` on the Opportunity, `mode=decisions`). If it no longer reproduces, say so and do not create a duplicate Solution.
4. **Place every case.** For each case id: covered by this Solution, or out of scope with a reason. A case never goes undeclared. Evidence the document has not placed yet is fixed in the problem document, not here.
5. **Stop at a choice that is the team's.** When covering a case means a trade-off a person owns (cost, a visible change, a promise to customers), do not choose: declare a `pm_exception` with the exact question and leave the Solution for them.
6. **Write the spec** with `atisbo_decide mode=apply_solution_spec`:
   - `problem` and `proposal` open with 2-4 plain sentences for a person: what happens, what changes in observable behaviour, for which cases. Technical detail goes under a `## Detalle técnico` heading at the end.
   - `hypothesis`: we believe [this response] will achieve [this result] for [this audience].
   - `successCriteria`: **one criterion per covered case whose text names its id**, how it will be verified in production, and the window. **Each criterion is copied verbatim into the delivery matrix, which allows 200 characters**: a longer one is refused. Put the measure that must not get worse in its own criterion, not inside another.
   - `decisionLog`: the reasoning, and each alternative as "what you ruled out — because why".
   - `constraints` and `files` when the work needs them.
7. **Declare the coverage** with `atisbo_decide mode=check_coverage`: covered cases by id, out-of-scope cases as "<id>: <reason>" (the declaration template shows the exact ids; they may carry the Opportunity prefix, while the criterion text names the short `case-N`). Read `problem_cases` in the answer — covered, out of scope, undeclared — and repeat until none is undeclared. Never re-classify the pieces of evidence; they move with their case.
8. Re-read the Solution and report whether it is ready for dispatch or what a person must answer first.

## Guardrails

- A Solution never covers a case it has no criterion for, and never drops a case without saying so.
- Do not write an implementation plan. The Solution says what must hold and how it is proven; how the repository changes is the implementer's craft.
- Do not invent the hypothesis or the success measure for a person to unblock a dispatch.
- Do not use legacy RICE fields to rank. Effort is said in words, never as a rank.

**Before and after.** You read what `opportunity-discovery` wrote and you write what `agent-dispatch` hands over and `delivery-validation` checks case by case. A criterion that does not name its case id is the one the receipt later refuses.

## Result

Return the Solution, each case with covered or out of scope and its reason, the criteria with their case ids, the alternatives ruled out, and any question left for a person.
