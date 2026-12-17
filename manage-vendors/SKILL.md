---
name: manage-vendors
description: "Run vendor spend in Economico from Claude: track vendor evaluations, model or adopt vendor agreements, record bills, card receipts and founder reimbursements, and review utilization and spend caps."
---

# Manage vendors and spend

Follow the `economico` skill for choosing the business, evidence, minor-unit money strings,
UTC `effective_at` and stable `idempotency_key` values. Describe each command with
`catalog {action: "describe", name}` before running it with `commands`. Never record
Economico's own plan invoices; the business's Economico plan contract is already in the books.

1. **Evaluate vendors (optional).** Track major tools or subcontractors under evaluation in the
   `vendor` pipeline with `opportunities.open`, `opportunities.stage` and `opportunities.link`.
2. **Set up the agreement.** Reuse an existing vendor party or contract when there is one.
   Otherwise create the vendor (`parties.create` with `categories: ["vendor"]`), look for its
   standard plan in `vendor_catalog` (no `business` argument): `vendor_catalog {action: "find",
   q}` with the vendor's name (or `domain` instead of `q`), then
   `vendor_catalog {action: "plans", slug}` for the matched vendor, then
   `vendor_catalog {action: "get", cid}` for the plan version the user's evidence shows. Adopt it
   with `contracts.adopt`, passing that version's `cid` and `template` as `vendorPlan` and the
   vendor party as `vendor.partyId`; describe it first for the rest. Or create
   an inline
   `rights-v2` vendor contract with `contracts.create` (`obligorRole: "vendor"`,
   `holderRole: "self"`, a `recognitionAccountCode` with `expenseFunction`, and
   `bridgeAccountCode: 1150` when prepaid). Accept it with `contracts.accept`.
3. **Record bills, receipts and payments.** Store the evidence with `documents.receive`. A
   card or cash receipt for a purchase paid at once is one `receipts.record`: it records the
   bill and its payment together, so record no separate payment for it. Run
   `contracts.sweep_due` for scheduled bills and amortization (it covers the whole business; see
   the `economico` skill) and `contracts.record_v2` for usage. Check open payables with
   `reports {action: "run", kind: "activity_claims"}` and record a payment that settles an
   existing bill with `payments.record` (`direction: "out"`). Keep company accounts apart from a founder's personal
   card, which the business owes back as a reimbursement (`2135`). Fix an expense account with
   `contracts.reclassify_mapping`.
4. **Review.** Show the vendor utilization and payable aging reports. Economico has no approval
   workflow; monthly or quarterly spend budgets are `at_most` targets in `plan-and-track`.
