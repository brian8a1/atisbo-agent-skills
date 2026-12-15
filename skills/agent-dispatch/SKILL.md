---
name: agent-dispatch
description: Separate Atisbo Backlog work an agent can take from work that still needs a person, then take or hand over only the former. Use when asked what an agent could pick up, when specified items are waiting, when the queue says implement or continue, or before giving implementation work to a coding agent.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Take or hand over Backlog work an agent can finish

Atisbo tells you which items are safe for an agent and which carry a decision only a person can make. The split is the point; the dispatch is the easy part.

## Procedure

1. `atisbo_lookup mode=work_queue view=executable`. Its `delegation` block splits the queue into what an agent can advance now, what carries a `pm_exception` with its reason, and what has no brief yet. `held_items` names the live holds.
2. Present what needs a person first and treat it as theirs. Read each reason out: it blocks a signature, touches many accounts, scores low against the strategy, or a previous attempt already missed. Never route around it.
3. An item with no complete brief goes to `solution-spec` first. An agent that starts from a title reconstructs the problem from scratch, and a Solution whose Opportunity has no complete problem document goes to `opportunity-discovery` before that.
4. **Check the item was decided, not just written.** Confirm in its document that it carries a hypothesis, a success measure, one criterion per covered case naming its id, and at least one alternative ruled out. When anything is missing, say so and go back to `solution-spec` or, if the choice is the team's, to `opportunity-decision`. Dispatching accelerates whatever was decided, including a first idea nobody compared.
5. Read `atisbo_lookup mode=implementation_context` for the product intent and the coverage template, then dispatch with `atisbo_decide mode=dispatch_solution`. The item moves to In Progress with an immutable Decision carrying the brief, and the answer returns a **hold token**: keep it. The hold lasts two hours, hides the Solution from other agents, and renewals and moves need the token. A hold held by another agent is refused; take over only with `force_reassign=true` and explicit authorization.
6. Do the work with `backlog-brief` for the context, reference `SEN-{n}` in the branch, title or body so a merge moves the item to In Review, and close with `handoff`.

## Guardrails

- Never dispatch an item carrying a `pm_exception`, even when the reason looks minor.
- Do not dispatch everything because it is offered. The value is the person keeping attention for the few items that need it.
- A missing hypothesis is a reason to pause, never a field to invent.
- Atisbo validates product traceability only. It never verifies code, tests or CI; that stays with GitHub and human reviewers.
- Do not create a parallel work item for the implementation. Dispatch the existing Solution.
- A dispatch that dropped may have landed: probe `atisbo_lookup mode=receipts` before resending.

**Before and after.** You hand over what `solution-spec` completed. What you dispatch returns through `handoff` and is checked by `delivery-validation`; only then can `outcome` say anything.

## Result

Return the dispatched items with their SEN ids and hold state, the list that still needs a person with each reason, any item sent back to `solution-spec`, and any item held back for a missing expectation.
