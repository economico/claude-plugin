---
name: manage-people
description: "Record people and payroll in Economico from Claude: employee, EOR, PEO and contractor arrangements, headcount membership, provider payroll runs and corrections, and people costs."
---

# Manage people and payroll

Follow the `economico` skill for choosing the business, evidence, minor-unit money strings,
UTC `effective_at` and stable `idempotency_key` values. Describe each command with
`catalog {action: "describe", name}` before running it with `commands`.

1. **Arrangements and headcount.** Check `parties {action: "list"}` to avoid duplicates. Create
   missing people with `parties.create`, record each arrangement with
   `people.record_arrangement` (`kind`: `employee`, `eor`, `peo` or `contractor`, citing the
   offer or agreement), and record team membership with `people.set_membership` so headcount is
   right.
2. **Payroll runs and contractor bills.** Record each provider payroll run (Gusto, Rippling,
   Deel, Remote and others) with `payroll.record_statement`, and correct one with
   `payroll.reverse_statement`. Wages post to `5110`, employer taxes to `5120`, benefits to
   `5130`, contractors and EOR to `5140`. Record the bank funding separately with
   `payments.record` (`direction: "out"`), allocated to the payroll payable it settles.
3. **Verify.** Show the people costs report and the income statement, the headcount, and any
   open payroll payables.
