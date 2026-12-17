---
name: fundraise
description: "Run a fundraise in Economico from Claude: set up the investor pipeline, track investors, record SAFEs, convertible notes and priced rounds, record the funding wires, and set round goals."
---

# Fundraise

Follow the `economico` skill for choosing the business, evidence, minor-unit money strings,
UTC `effective_at` and stable `idempotency_key` values. Describe each command with
`catalog {action: "describe", name}` before running it with `commands`. Economico records the
round; it does not sign documents or move the money.

## 1. Fit the pipeline to the round

Read existing pipelines (`subjects {action: "list", type: "pipeline"}`), the cap table report,
`business {action: "get"}` and `targets {action: "list"}`. Recommend one and confirm before
`pipelines.define`:

- **Rolling SAFEs, notes or angels (default):** `financing` with `target` 500, `intro` 1000,
  `first_meeting` 2000, `diligence` 4000, `verbal_commit` 7500, `docs` 9000.
- **Priced round with a lead:** `target` 500, `intro` 1000, `first_meeting` 1500,
  `partner_meeting` 3500, `diligence` 5500, `term_sheet` 7500, `docs` 9000.
- **Grants or venture debt:** `identified` 1000, `application` 2500, `review` 5000,
  `approved` 8500.

## 2. Record a closed SAFE, note or round

1. **Track investors.** Create each investor without categories (`parties.create`), open the
   pursuit with `opportunities.open` (`pipelineKey: "financing"`), move it with
   `opportunities.stage` and record passes with `opportunities.lose`.
2. **Record the signed instrument.** Store it with `documents.receive`, create the `rights-v2`
   contract with `contracts.create` (with `partyCategories: {"investor": ["investor"]}` in its
   `definition`), link
   it with `opportunities.link` and accept it with `contracts.accept`.
   - Equity rounds use `governance` clauses (`share_class`, `equity_issuance`,
     `pro_rata_right`, `board_seat`, `protective_consent`); record later actions with
     `contracts.record_governance`.
   - SAFEs use the `BNDCP` financial clause with `valuationBasis` (`"post_money"` or
     `"pre_money"`) and `valuationCapMinor`; notes and debt use `PAM`, `ANN`, `LAM` and the
     others the schema lists. Record disbursements, repayments and conversions with
     `contracts.record_position`, and accruals with `contracts.sweep_due` (business-wide; see
     the `economico` skill).
3. **Record the wire.** Find the funding claim and its `component` in
   `reports {action: "run", kind: "activity_claims"}` and record the incoming money with
   `payments.record` (`direction: "in"`) against it. Show
   `contracts {action: "entitlements", party_id}`, the cap table and the balance sheet.
