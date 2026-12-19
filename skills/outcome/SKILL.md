---
name: outcome
description: Review and record the observed Outcome of a Done Atisbo Solution after launch, and decide what happens next. Use when a product manager, designer, or engineer has post-launch metrics, research, incidents, customer evidence, or an observation window and needs to compare the result with the original expectation as success, partial, miss, or unexpected.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Record post-launch learning

Close the loop only with observed evidence. Output such as a design, PR, merge, or deployment is not an Outcome.

## Procedure

1. Resolve the Solution with `atisbo_lookup` and verify that it is **Done/Launched**. Read its Opportunity, Decision history, and Living Document.
2. **Retrieve the expectation first, before looking at any result.** The Living Document holds the hypothesis, the success criteria and the measure that was not supposed to get worse, recorded when the Solution was created. Read them and state them out loud before the evidence, so the comparison is against a number that already existed.
   If no expectation was recorded, say so explicitly, classify with low confidence, and note that this Solution cannot be honestly graded. Do not invent what "we expected" after seeing the result.
3. Establish the baseline, post-launch value or qualitative observation, measurement window, affected segment, source, and confounders.
4. Use `atisbo_analyze` when Atisbo contains the necessary multi-entity or time-window data. If a supplied external metric or research result is not yet in Atisbo, capture it with `atisbo_capture` before recording the Outcome.
5. Check the side effect, not only the target. Ask what the recorded expectation said must not get worse, and look for it — a target measure that moved while a neighbouring one broke is not a success. Ask the same about newer Signals on the parent Opportunity.
6. Compare evidence with the expectation and propose one classification: `success`, `partial`, `miss`, or `unexpected`.
7. Stop when the window is incomplete or evidence is insufficient. State exactly what and when to measure next.
   **Two different jobs reach this skill from the queue.** `record_outcome` is the one mechanical closure an agent may carry: you are an *independent verifier*, you run the fixed verification recipe recorded with the delivery, and you record `success` only when every step is green. Anything ambiguous, failed or regressed is not yours to record: it goes to the person as `review_outcome` with what you saw. `review_outcome` is the person's surface for judging an Outcome.
8. After human confirmation, call `atisbo_decide` with `mode: record_outcome`, the before/after values when available, and concise learning notes.
   **Human-summary-first.** Open the learning notes with 2-4 plain-language sentences — what was observed, why it matters, what it means for the next step — before any metric dump or query output. No jargon-first openers, no ALL-CAPS emphasis. Put raw evidence/numbers under a `## Detalle técnico` heading at the end; it renders collapsed by default, and the raw notes still carry everything. Forward-only — do not rewrite past Outcomes to match this.
9. **Ask what happens next and record it.** There are four answers and they are mutually exclusive:
   - optimize the current solution — value was created, now capture more of it;
   - try a different solution — the problem hypothesis stands, this response did not work;
   - go after a different problem — the problem chosen was not what blocked the result;
   - go after a different objective — this lever is exhausted or cannot be moved.
   Log the human's answer with `atisbo_decide` `mode=log_decision`, `decision_type=product_decision`, naming the branch and the reason. A `miss` without a recorded branch is indistinguishable from abandonment, and the pull toward "optimize" after any investment is the well-documented sunk-cost trap — name it when the evidence points elsewhere.
10. Report the stored Outcome, the recorded next branch, and any reopened Opportunity or follow-up Decision indicated by newer Signals.

## When a shipped Solution did not cover every case

A Solution can read Resolved or Waiting for result while a case of the problem document is still open. The document decides: writing it with the state of each case settles the Opportunity.

A delivery already does this for what it can prove: it closes the cases its Solution declared covered and its receipt verified, and the Opportunity reads Partly worked when one stays open. Use the steps below when production says something else.

1. **Prove the case is still open.** Check it against the version production serves. A case with no `state` is not proof of anything; a case marked `open` is a lead to verify.
2. **Mark each case** in the problem document (`atisbo_decide mode=write_problem_document`): `closed` with `closed_by` (the Solution or change that fixed it), or `open`. Send the state of every case; an `open` kept from an earlier version does not count. The write settles the Opportunity: every case closed → Resolved; some open after a delivery → Partly worked; none closed → Didn't work. Read `settlement` in the answer. If it was applied, go to step 5.
3. **Without a problem document, or at launch, mark it Partly worked by hand, and only for the Opportunity that failed.** A Solution can cover several Opportunities. Which call to use depends on when you find out:

   | When | Call | Who goes back to Open to work |
   |---|---|---|
   | At launch | `mode=update_solution lifecycle=LAUNCHED` with `criteria_left_out: ["[followup:<opportunity id>] <criterion>"]` and `criteria_left_out_reason` | Only the Opportunities named. With `[followup]` and no id, the owner |
   | After launch, the criterion was declared left out, no Outcome yet | `mode=update_solution` without `lifecycle`, same marker, quoting the criterion exactly | Only the Opportunities named |
   | After launch, nothing was declared left out | `mode=record_outcome outcome=partial`, with the person's confirmation | Only the owner |
   | After launch, nothing was declared, and the one that failed is **not** the owner | Do not record `partial`: it would reopen the wrong Opportunity. Capture the evidence about the one that failed and tell the person | None until that evidence is judged |

4. **By hand, an Outcome already recorded as Worked** is changed only when the person asks for it. The usual case is a success the system recorded by itself after 14 quiet days: silence is not proof that each case was fixed. Say in the note what it replaces; the earlier value stays in the history.
5. **Read the Opportunity back.** It reads Partly worked inside Open to work when that was its latest delivery and no other Solution is open or still waiting for its result. The other covered Opportunities keep their state.
6. **Do not create the follow-up Solution.** The person opens it, for the open cases only; the Opportunity then reads In work.

## Guardrails

- Do not infer impact from completion, launch, adoption anecdotes, or the absence of complaints.
- More adoption is not automatically good. A feature that is used more may mean users are stuck, retrying, or being pushed — read the direction of the evidence, not only its volume.
- Preserve contradictory evidence and confounders.
- Do not rewrite the historical Solution to make the Outcome look better.
- Create a follow-up Solution only after the branch is recorded, and through `solution-spec` (or `opportunity-decision` when the choice is the team's) — including when the branch is "try a different solution". On an Opportunity that already closed, do not create work yourself: surface it to the person, whose try-again flow reopens it.
- When the queue row is `review_decision`, an Outcome was recorded as non-success with no branch after it: the branch is what is missing.

**Before and after.** You grade against the expectation recorded when the Solution was created — that is why it must be read before any result. The branch you record reopens `solution-spec` (another solution) or `opportunity-discovery` (another problem), which is how the cycle continues instead of ending.

## Result

Return the recorded expectation, the observed evidence, the side effect checked, comparison window, confirmed classification, the next branch with its reason, and the stored Outcome reference.
