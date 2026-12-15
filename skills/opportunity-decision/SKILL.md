---
name: opportunity-decision
description: Support and record a product decision for one Atisbo Opportunity. Use when a product manager or designer is comparing responses, needs the evidence and contradictions behind an Opportunity, wants to explore several candidate solutions before committing, create or update a Solution, record alternatives and reasoning, set an explicit priority boost, or decide that more evidence is required.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Make an Opportunity decision

Help the human choose a response to a confirmed Opportunity when the choice is theirs: several materially different responses, a trade-off a person owns, or a `pm_exception`. When the response is already clear and only has to be written down, `solution-spec` completes the Solution from the problem document instead. Atisbo supplies evidence and memory; the human retains authority.

## Procedure

1. Resolve the Opportunity with `atisbo_lookup` and read its **problem document** first (`mode=knowledge` scope claim, then `mode=open ref=document://<id>`): what happens, its cases, its reach and what is still open. If it is missing or incomplete, go to `opportunity-discovery` before choosing anything. Then read related Solutions, recent Decisions, and only the cited raw Signals needed to judge the choice. **Verify the premise before trusting it** — a claim's own framing can be wrong (a field it says is missing already exists, a bug it describes was already fixed elsewhere). If the premise doesn't hold, that is the finding: say so and stop, don't propose a response to a problem that isn't real.
2. **Size it with `atisbo_analyze`, don't reason from one item.** This is the default, not a conditional step. Get a real count: how many times has this actually happened, over what window, how many entities does it touch. "Happened once, urgently" and "happens constantly, quietly" are different problems that call for different responses, and a single Signal cannot tell you which one you have.
3. **Sharpen only what the problem document leaves open.** The document already states the problem, its cases and its cause; do not re-derive them. State what is still missing in the user's terms, not the product's:
   - the job: when [circumstance], the user is trying to [job], so that [outcome], without [pain];
   - the segment by behaviour, not demographics — read account, signal origin, modality and recency from the evidence, and name the behaviour the affected users share;
   - the root cause you believe is behind it, and which cited evidence supports it — trace it back to where it actually starts, not to the nearest symptom, and name what else could break or improve from the same fix.
   Say which of the three is guesswork. A problem that can only be stated as "users complain about X" is not ready for a response.
   **Match the evidence bar to what kind of claim this is.** A feature-shaped Opportunity needs a different bar than a bug-shaped one: look for market or competitive signal backing a feature ask; look for reproduction and blast radius backing a defect. Applying one checklist to both produces a confident answer to the wrong question.
4. **If this Opportunity shares its root cause with another one, say so and merge them.** Don't write two separate recommendations for the same underlying problem. Use `atisbo_decide mode=combine_claims`, and put the shared analysis in ONE place — a Living Document scoped to the surviving claim (`atisbo_capture mode=update_artefact` / `create_living_doc`) — so the Solution's brief can cite it instead of re-deriving or duplicating it later.
5. **Produce several candidate responses, not one.** Reaching for the first workable idea is the default failure of this step and it caps the outcome before the work starts. Generate at least three materially different candidates by forcing different angles — substitute a part, combine two things, invert the flow, remove a step, add or remove a constraint, make the problem unnecessary, make the state self-evident. Judge nothing while generating.
6. Present, together and comparable:
   - the problem, affected users/accounts, and the job from step 3;
   - evidence supporting it and contradictory evidence, including the sizing from step 2;
   - every candidate with its tradeoff, not only the recommended one;
   - existing Solutions and prior decisions, including alternatives rejected earlier;
   - assumptions, missing evidence, and reversibility;
   - the exact decision that remains human-owned.
7. Do not write while the user is exploring. After an explicit decision, use `atisbo_decide` to create/update the Solution or log the Decision with its reasoning and alternatives.
8. **Record the expectation with the Solution, before anything is built.** Call `atisbo_decide` `mode=apply_solution_spec` with:
   - `hypothesis`: we believe [this response] will achieve [this result] for [this audience];
   - `successCriteria`: the observable measure that would prove it, the window in which to look, and the measure that must NOT get worse as a side effect;
   - `decisionLog.alternatives`: the candidates from step 5 that were not chosen;
   - `decisionLog.reasoning`: why this one won over those.
   Without this the Outcome is later decided from memory, and the rejected options are gone exactly when a failed attempt makes them valuable again.
   **Human-summary-first.** `problem`, `proposal`, and `hypothesis` open with 2-4 plain-language sentences for a human PM — what the problem is, why it matters, what the response changes — before any evidence dump. No jargon-first openers, no ALL-CAPS emphasis, no unlabeled bullet fragment as the first line. Technical evidence (file:line citations, commit SHAs, metric dumps, query output) goes under its own `## Detalle técnico` heading at the end of the field — the dashboard renders that heading and everything after it collapsed by default; a human expands it, an agent reading the raw field still sees all of it. Applies going forward only — never restructure an existing Solution's recorded fields to add this.
9. Re-read the Opportunity/Solution and report the resulting **Backlog** item, state, priority boost, and Living Document reference.

## Guardrails

- Never present a single response as the only response. When the user wants one recommendation, still name what was considered and rejected.
- Do not generate a technical implementation plan; the decision records what and why, not how a repository must change.
- Do not use legacy RICE fields to rank the Backlog. Use Atisbo's returned priority and only apply `priority_boost` when the human explicitly chooses it.
- Effort belongs in the conversation, never in the ranking. Say roughly what a candidate would cost so the human can weigh it; never present the cheapest option as the prioritized one.
- Do not erase contradictory evidence or rejected alternatives.
- Use `atisbo_map` only when the confirmed decision changes a Group, node, anchor, or metric relationship.

**Before and after.** You judge a problem that Opportunity Discovery already wrote down. What you record here is read later by `solution-spec` and Agent Dispatch before work is handed over, by Backlog Brief when someone picks it up, and by Outcome to grade the result against a measure that already existed. An unrecorded expectation is not a gap in this step — it is a missing input in the next three.

## Result

Return the confirmed Decision, created or updated Solution, the recorded expectation and success measure, supporting references, rejected alternatives with their reasons, and the remaining measurement question.
