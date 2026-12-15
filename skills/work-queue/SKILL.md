---
name: work-queue
description: Walk everything in Atisbo that needs work, in the order the queue returns it, and route each row to the right next step — discovery of an Opportunity, completing a draft Solution, implementation, validation, outcome — leaving to the person only what is theirs. Use when asked what to do next, to work or drain the backlog, to review all the Opportunities, or when an agent starts a session with no specific item.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Walk the queue

The queue is the one ordered list of what to do next. Your job here is to read it, decide for each row whose work it is, and send it to the step that does it. You do not do the steps yourself in this skill.

## Procedure

1. Call `atisbo_orient` with `mode=snapshot` once, for the workspace and its strategy. Then `atisbo_lookup mode=work_queue view=executable`: what you can finish now; `held_items` names the live holds. Opportunities that need a problem document, and attempts that came back, are listed separately in `view=propose` as `create_followup` rows: read that view too, or the discovery work never shows up. Page with `next_cursor` and read the `completion` counts so you know how much there is.
2. Take the rows **in the order returned**. The order is Atisbo's evidence-weighted priority and the Backlog's manual rank. Never re-rank by effort, by what looks easy, or by RICE.
3. Route each row by what it says it needs:

| The row says | The next step |
|---|---|
| `create_followup`, or an Opportunity with no complete problem document, or one that came back after an attempt | `opportunity-discovery` (do not create the follow-up Solution; it is opened from the Opportunity afterwards) |
| `review_opportunity`: a single piece that waited past its window | read it; confirm or dismiss with a reason (`opportunity-discovery`, step 2) |
| `write_brief`: a Solution with no brief | `solution-spec` |
| `implement` or `continue` | `agent-dispatch` to take it, `backlog-brief` to load the context, then do the work, then `handoff` |
| `validate_delivery` | `delivery-validation`, by an agent that did not write the change |
| `record_outcome`, `review_outcome`, `review_decision`, `create_followup` | `outcome` |
| `held_by_other` | informational: someone else holds it; do not take it |

4. **Rows that wait on a person are theirs.** List them with `view=needs_pm` (one row per ask) and a Solution carrying a `pm_exception` with its reason. Do not work them and do not route around the reason.
5. **Hold what you work.** Lock an Opportunity with `atisbo_decide mode=claim_hold hold_op=take agent_name=<you>` before you investigate it, renew while you work, and release it when you finish. A Solution is held by dispatching it. A hold hides the row from other agents; it never closes it.
6. After each row, read the queue again. The next row may have changed because of what you just did.
7. A write may have landed even when the connection dropped: probe `atisbo_lookup mode=receipts` before sending it again.

## Guardrails

- Never take work another agent or a person holds without explicit authorization.
- Do not work two rows at once, and do not leave a hold you no longer use.
- A row you cannot advance is reported with its reason, not skipped quietly.
- The queue never says a delivery is an Outcome. A merge, a deploy and a green check are output.

**Before and after.** Everything the other skills write is what puts the next row in the queue: a complete problem document opens the brief, a complete brief opens dispatch, a delivery receipt opens validation, a validated launch opens the Outcome.

## Result

Return what you advanced (row, step, result), what you left to a person with each reason, and what you skipped or could not advance and why.
