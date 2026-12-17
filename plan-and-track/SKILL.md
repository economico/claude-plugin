---
name: plan-and-track
description: "Set and track goals, KPIs, OKRs, quotas, spend budgets, burn caps, measures, plan-vs-actual and custom views in Economico from Claude, always measured from the live books and pipelines."
---

# Plan and track

Follow the `economico` skill for choosing the business, minor-unit money strings, UTC
`effective_at` and stable `idempotency_key` values. Describe each command with
`catalog {action: "describe", name}` before running it with `commands`. Measures, targets and
custom reports never post to a ledger; progress always reads live from the books and pipelines.

1. **Inspect first.** Read `measures {action: "list"}` and `targets {action: "list"}` and reuse
   a measure that already fits.
2. **Define and test measures.** Read `report_sql {action: "schema"}`, test the SQL with
   `measures {action: "try", definition, from, through}` over a real date window, then save it
   with `measures.define`.
3. **Goals, quotas and budgets.**
   - Group related targets under a `plan` or `round` label.
   - Record each target proposed first with `targets.define`, show the numbers, and activate it
     with `targets.activate` once the user confirms.
   - Model spend budgets and burn ceilings as `comparison: "at_most"` targets, for example
     monthly caps over the payroll accounts (`5110`–`5190`) or over the hosting and software
     accounts the founder names, chosen from the accounts with postings in
     `ledgers {action: "balances", ledger_id}` (the ledger from `ledgers {action: "list"}`) and
     checked with `measures {action: "try"}` against real postings.
   - Check pace and cover with `targets {action: "read", id}`. Revise a target by recording it
     again with `targets.define` and its `expectedVersion` and a reason; archive old goals with
     `targets.archive` and relabel with `targets.label`.
4. **Custom views.** Use `report_format {action: "guide"}` and `report_sql {action: "schema"}`,
   check with `report_format {action: "check", definition}` and preview with
   `reports {action: "preview", definition}` before saving with `report_definitions.publish`
   or pinning with `report_definitions.pin`.
