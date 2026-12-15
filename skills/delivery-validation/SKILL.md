---
name: delivery-validation
description: Independently check that a delivered Atisbo Solution accounts for the problem it claimed to solve — every case of the problem document declared, every covered case proven by a criterion exercised in the running product. Use when the queue says validate_delivery, when an item sits In Review with no receipt, or before a reviewer launches it. Run it as a different agent from the one that wrote the change.
compatibility: Needs an Atisbo workspace connection over Streamable HTTP MCP (https://app.atisbo.dev/api/mcp) with a Bearer API key generated in the Atisbo app under Settings > Account > Connect agents. Requires network access.
---

# Validate the delivery, cold

You check traceability and the real path, never code quality. Atisbo does not verify tests, types or CI. The question is: does this work account for every case it says it covers, and does the running product show it?

## Procedure

1. Read the declaration template and the recorded criteria with `atisbo_lookup mode=implementation_context solution_id=<id>`, and the problem document it points to (`mode=open ref=document://<id>`).
2. **Start cold on purpose.** You did not write this change, so you cannot reason that it should work; you can only look. Never merge this step into the agent that implemented it.
3. Follow the chain link by link: signal → case → criterion → proof. Every case of the document is declared (covered, or out of scope with a reason), and every case declared covered is named by a criterion whose verification you can repeat.
4. **Exercise the real path.** Repeat the exact call sequence from before the change and compare field by field. A change that looked right once shipped with a link its own consumer could not resolve.
5. Record the receipt with `atisbo_decide mode=validate_delivery`, one entry per criterion:
   - `production_verified` needs a live-app URL or a log reference the server can check; `preview_verified` names the deployment, the actor and the scenario; `not_applicable` and `superseded` need a note.
   - CI green and a successful deploy never resolve a criterion by themselves.
   - Read `launch_gate`: it needs at least one `production_verified` criterion, and every criterion still incomplete must be declared as left out at launch.
   - The receipt is overwritten, not appended: re-send every entry.
6. If you cannot exercise the real path (a missing credential, an endpoint that needs a key), do not report success. Say exactly which command or access is missing and declare an `operational_block` or `pm_exception`.

## Guardrails

- You close `validate_delivery`. You do **not** record the Outcome: delivery is not an Outcome, and no amount of verification makes it one.
- Do not re-classify evidence; that was decided in the problem document.
- Never claim Atisbo validated code, tests, accessibility, security or design quality.
- An incomplete criterion without a note keeps the Solution in the queue; say why in the note rather than forcing it through.

**Before and after.** You check what `handoff` delivered against what `solution-spec` promised. A resolved receipt is what lets a reviewer launch it, and the launch is what opens `outcome`.

## Result

Return the receipt per criterion with its evidence, the launch gate verdict and what is missing, and any block or exception declared.
