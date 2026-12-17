---
name: manage-sales
description: "Run sales and customer billing in Economico from Claude: design the sales pipeline, track deals, create and accept customer agreements, bill and record collections, and pair the motion with targets and quotas."
---

# Manage sales and customers

Follow the `economico` skill for choosing the business, evidence, minor-unit money strings,
UTC `effective_at` and stable `idempotency_key` values. Describe each command with
`catalog {action: "describe", name}` before running it with `commands`.

## 1. Fit the pipeline to the sales motion

Read existing pipelines (`subjects {action: "list", type: "pipeline"}`), plans
(`subjects {action: "list", type: "template"}`) and contracts first. Then recommend one setup
and confirm it before `pipelines.define`:

- **Self-serve or fully metered:** no per-customer pipeline; record sign-ups as contracts and
  watch the SaaS metrics report and `plan-and-track` targets.
- **Sales-assisted upgrades:** a `customer` or `expansion` pipeline (`pql` 1500, `discovery`
  2500, `proposal` 5000, `security_legal` 7500, `commit` 9000).
- **SMB or mid-market sales (default):** `customer` with `lead` 1000, `qualified` 2500,
  `demo` 4000, `proposal` 6000, `negotiation` 8000.
- **Enterprise:** `discovery` 1000, `qualification` 2000, `evaluation` 4000, `proposal` 6000,
  `security_legal` 7500, `negotiation` 8500.
- **Consulting or agency:** `inquiry` 1000, `scoping` 3000, `proposal` 5500, `sow_review` 8000.

Keep an existing custom pipeline unless the user asks to change it.

## 2. From deal to cash

1. **Track prospects.** Create each prospect without categories (`parties.create`), open the
   deal with `opportunities.open`, move it with `opportunities.stage`, tag it with
   `opportunities.label` and record a loss with `opportunities.lose`.
2. **Sign.** Create the draft `rights-v2` agreement with `contracts.create`, with
   `partyCategories: {"customer": ["customer"]}` in its `definition` so acceptance makes the
   party a customer and keeps its other categories. Link it to the deal with
   `opportunities.link` and accept it with `contracts.accept`.
3. **Bill and collect.** Run `contracts.sweep_due` for scheduled billing and recognition (it
   covers the whole business; see the `economico` skill), and
   `contracts.record_v2` for usage and delivery. Check open invoices with
   `reports {action: "run", kind: "activity_claims"}` and record money received with
   `payments.record` (`direction: "in"`), or `payments.process` when a processor took a fee,
   citing each `claimId` and `component`.
4. **Review.** Show the pipeline, SaaS metrics, aging and contract deadline reports.
5. **Targets.** Suggest won-value targets or per-rep quotas through `plan-and-track`.

Emailing an invoice or a reminder to the customer is not offered by this connector. Record the
invoice here and tell the user that sending it by email is in the full setup at
`https://economi.co/connect/`, or that they can send it themselves. Automatic customer email
turned on there may still run when the invoice or payment is recorded; if the user asked that
the customer not be contacted, follow the `economico` skill and stop first.
