---
name: opportunity-discovery
description: Investigate one Atisbo Opportunity until its problem is understood, then write its problem document. Use when an Opportunity has no problem document, has one of an older form, came back after an attempt, or the work queue says to write it — and before anyone creates a Solution for it. Decides first whether the problem is worth it; if it is not, closes it as noise with the reason.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access. Reading the code of the product the Opportunity is about needs that repository.
---

# Understand an Opportunity before anyone answers it

The problem document is not a form to fill. It is what is left on the page after you understood the problem. Atisbo checks its structure; it cannot check whether you understood. That part is this skill.

## Procedure

1. **Open the Opportunity.** Take it from the Work Queue (`atisbo_lookup mode=work_queue`) or from the user. Read it with `atisbo_lookup mode=get claim_id=<id> depth=work`, then its document: find it with `mode=knowledge` (scope claim, doc_type living) and open it with `mode=open ref=document://<id>`. The open read gives you `problem_document` and `problem_turn` as data, and `known_by_system`: Evidence and account counts, who is affected, earlier attempts and related Opportunities. State those; never estimate them. A document still in the earlier form (`what`, `when`, `where`, `expected`, `proven_causes`) is refused as an update: rewrite it whole in the current shape below. The `document_id` that `implementation_context` returns is the **Solution's** own document, not the problem document; the problem document is the one `mode=knowledge` finds under the Opportunity.
2. **Decide whether it is worth it, before anything else.** Read the Evidence. If the problem does not exist, no longer happens, or does not matter to this team, close the Opportunity as noise with the reason (`atisbo_decide mode=triage`) and stop. A document for a problem that is not worth it is work nobody asked for.
3. **Separate mixed problems first.** If the pieces describe different behaviours that need different answers, move them with `atisbo_decide mode=split_snippet` or `reassign_snippet` and write one document each. Two problems never share a document.
4. **Investigate until you know.** Do all that applies:
   - see it or reproduce it in production;
   - read the code in the repository, and say what it does as behaviour;
   - read the data and analytics Atisbo gives you (`atisbo_lookup`, `atisbo_analyze`), and the earlier attempts and Decisions;
   - look for related Evidence and Opportunities;
   - get any Evidence that is missing yourself.
5. **Check everything you can still check before you write.** A count that moved, whether the other pieces share the cause, who launched a delivery, whether an earlier fix still reproduces. Never leave a findable gap in the text as "I did not check". What truly cannot be known yet becomes an unknown cause: what is missing, who can get it (`agent` or `person`) and what you tried. A choice only the team can make is a `person` question with the exact question, never a hole in the facts.
6. **Write it** with `atisbo_decide mode=write_problem_document`, following that mode's usage notes:
   - **Explanation, for a person, in prose and in the third person:** what the problem is and for whom; the characteristics and patterns of its cases, grouped by behaviour and never one line per report; how many people and accounts it touches, in the real counts you read; why it deserves attention; how it should behave. Say in words what you checked and what you inferred. Cite Evidence as `snippet://<id>`. No ids, paths, commits or code in it.
   - **Cases:** each a different behaviour, with what defines it and its cause told as behaviour. The proof (file and line read, reproduction, query) goes in `checked`; if you could not prove it, point to an unknown cause instead. Dates, times and code names belong to the record, not to the case. A case that mentions an earlier fix says what that attempt addressed, never what should change.
   - **The state of each case:** check it in what production serves today. `closed` when that case no longer happens, with `closed_by` (the Solution or change that fixed it, or "expected behaviour" and how you checked it) and `closed_at`; otherwise `open`. A case you could not check carries no state.
   - **Coverage:** every piece of Evidence placed in a case, set aside as a duplicate, or discarded with a reason.
   - **Evidence of another problem leaves the Opportunity.** Read every piece while you check the cases. One that tells a different problem is not `irrelevant`: take it out before you write, with `atisbo_decide mode=split_snippet` and its `snippet_id`, without `title`. Atisbo places it in the Opportunity it belongs to, or sends it to Review. Leave it out of the coverage. Do it only when you are sure; in doubt it stays, and if no piece belongs, tell the person instead. `irrelevant` is for a piece that says nothing about any problem.
   - **The shape the write accepts:** `explanation` (prose, up to 8,000 characters); `cases[]` with `id` (`case-1`, `case-2`…), `case` (up to 200 characters), `characteristics`, `cause`, either `checked` (what proves it) or `cause_id` (pointing at an unknown cause), never both, and `state`, `closed_by`, `closed_at`; `unknown_causes[]` with `id` (`cause-1`…), `cause`, `missing`, `depends_on` (`agent` or `person`), `question`, `tried`; `evidence[]` with `source`, `date`, `detail`, `case_ids`; `coverage[]` with `snippet_id`, `status` (`represented`, `duplicate`, `irrelevant`, `contradictory`), `case_id` or `duplicate_of`, `reason`. The refusal names the field it did not accept; the usage notes of the mode carry the full contract.
7. **Read `settlement` in the answer.** The cases settle the Opportunity: every case closed, with the document complete → Resolved; some open after a delivery → Partly worked, back in Open to work; none closed after a delivery → Didn't work. One that came back closes too when every case is closed, until another report arrives. When nothing changed, it says why: do that, or tell the person. Do not force the state with `triage` or `record_outcome`, and do not open the follow-up Solution.
8. **Read it back** with `atisbo_lookup mode=open ref=document://<id>`. Confirm whose turn Atisbo reports. Read the explanation as the person who has never seen the Opportunity would: do the five answers — what it is, its cases, its reach, why it matters, how it should behave — appear without opening anything else?

## Guardrails

- Never write a solution, a plan or a change request. Describe what happens and how it should behave. Atisbo refuses a plan and says where.
- Only a person accepts a cause without proof. Never reword an answered question or an accepted cause.
- A write may have landed even when the connection dropped. Read the document back (`mode=open`) or probe `atisbo_lookup mode=receipts` before sending it again.
- You never write the Opportunity's summary; it follows the document.
- A deduplicated piece and a piece judged redundant do not count toward the reach the system reports: say that when your count differs from it.

**Before and after.** `work-queue` or a person sends you here; `signal-review` leaves one problem per Opportunity and this skill leaves it understood. `solution-spec` then writes the response case by case (or `opportunity-decision` when the choice is the team's), and an agent key cannot create or complete a Solution on an Opportunity whose document is incomplete.

## Result

Return the Opportunity, the document or the noise reason, the turn Atisbo reports, what you checked and how, and the open questions with whose they are.
