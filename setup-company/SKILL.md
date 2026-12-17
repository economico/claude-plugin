---
name: setup-company
description: "Set up a company's foundation in Economico from Claude: business profile, a past incorporation, bank accounts, cards and wallets, founder equity, cap table and ownership, verified from the books."
---

# Set up the company

Follow the `economico` skill for choosing the business, evidence, minor-unit money strings,
UTC `effective_at` and stable `idempotency_key` values. Describe each command with
`catalog {action: "describe", name}` before running it with `commands`.

1. **Inspect first.** Read `business {action: "get"}`, `accounts {action: "list"}`,
   `parties {action: "list"}` and `reports {action: "run", kind: "cap_table"}` to see the legal
   form, existing bank accounts, cards and wallets, parties and ownership.
2. **Profile and incorporation.** Update the description or website with `business.update` when
   the user supplies them. Record an incorporation that already happened with
   `business.incorporate`: store the certificate and the assignment of the project's contracts
   with `documents.receive`, then pass that document as `source_document_id` beside `input`.
   It does not form or register a company.
3. **Bank accounts, cards and wallets.** Reuse an account `accounts {action: "list"}` already
   shows. Register each new evidenced account with `accounts.register` (`financialAccountId`,
   `name`, `currency`, `kind`). Never invent account or routing numbers.
4. **Owners and equity.** Never invent share counts, par values or elections. Store the signed
   documents with `documents.receive`, then create and accept `rights-v2` contracts
   (`contracts.create`, `contracts.accept`) with `governance` clauses such as `share_class`,
   `equity_issuance` (founder restricted stock is an issuance with
   `grantType: "restricted_stock"`), `option_pool`, `option_grant`, `capital_account`,
   `board_seat` and `protective_consent`, or `financial` clauses for loans, notes and SAFEs.
   Record later actions with `contracts.record_governance` and `contracts.record_position`,
   and scheduled vesting with `contracts.sweep_due` (business-wide; see the `economico` skill).
   Keep each founder as an individual party
   (`parties.create` with `categories: ["founder"]`).
5. **Verify.** Show `contracts {action: "entitlements", party_id}`, the cap table, capital
   accounts and balance sheet reports, and list missing legal documents as open gaps.
