---
name: handoff
description: Hand completed work back to its existing Atisbo Solution for review — the coverage declared, the delivery receipt recorded, and the item moved to In Review in one call. Use when a PR, a design or another artifact is ready for human review and belongs on a Solution that already exists.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Hand completed work to In Review

Connect the artifact the user already produced to the Atisbo Backlog. Verify with the user's native tools; Atisbo preserves the product thread, the traceability and the review state.

## Procedure

1. Inspect the artifact with the tools at hand. For code, read the diff or PR, the checks, migrations and deployment risk. For design, inspect the file or export and identify the changed behaviour, the open questions and the review status.
2. Resolve the existing `SEN-{n}` or Solution with `atisbo_lookup` and read `mode=implementation_context` and recent comments for changed constraints. Confirm it is the work this artifact addresses.
3. Summarize the observable behaviour per case, the trade-offs, the verification you performed, the open risks and the artifact reference. Do not paste a terminal log.
4. **Ask what the launch needs beyond the merge**, and record the answers that exist; naming the ones that do not apply is part of the handoff:
   - can the expected result be observed, or will the Outcome be unmeasurable;
   - who outside the team must know before users see it;
   - who is exposed first, and what makes it reversible.
   An unmeasurable launch is a blocker now, because the loop cannot close without it.
5. **Deliver in one call** with `atisbo_decide mode=deliver`: the coverage patch, the coverage declaration (`check_coverage` fields), the delivery receipt and the hand-off (comment, PR URL, `lifecycle=IN_REVIEW`). It answers `delivered=true`, or false with every blocker; recorded steps stay, so fix and re-send. The receipt does not resolve while a case is undeclared or while a case declared covered has no criterion naming its id.
   The comment opens with 2-4 plain sentences (what changed, why it matters, what a reviewer must know); file and line detail goes under a `## Detalle técnico` heading at the end.
6. Delivery stops at **In Review** by design. A reviewer verifies in production and launches with `mode=update_solution lifecycle=LAUNCHED`; the launch gate checks the receipt against the current commit. A case that was not built is declared in that same call with `criteria_left_out: ["[followup:<opportunity id>] <criterion>"]`: only the Opportunity named goes back to Open to work as Partly worked, and the others it covers are not affected. Name it in the handoff comment so the reviewer can declare it; after launch it can no longer be declared. `delivery-validation` produces that receipt when someone else must.
7. Use `atisbo_decide mode=log_decision` only for a technical or design choice that changes product behaviour or future constraints. Re-read the item and report its state.

## Guardrails

- Do not claim Atisbo validated code, tests, accessibility, security or design quality.
- Report launch questions that do not apply as not applicable; never invent an audience or a rollout.
- Do not create a new Opportunity or Solution for the artifact; attach it to the existing item.
- In Review needs a person's approval. A PR, a merge, a design link and a deployment are not an Outcome.

**Before and after.** You close what `agent-dispatch` handed over and `backlog-brief` loaded, against the criteria `solution-spec` wrote. Whether the result can be observed is decided here, not later.

## Result

Return the Atisbo item, the artifact link, the coverage and receipt state, the checks you ran, the material decisions, whether the result is measurable, who still needs to know, the open risks and the confirmed In Review state.
