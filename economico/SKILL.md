---
name: economico
description: "Keep an Economico business's books from Claude: record customers, vendors, agreements, invoices, bills, receipts and payments, then read statements, cash, burn and runway back from the ledger."
---

# Economico in Claude

Economico keeps one business's double-entry books as an evidenced, append-only history.
The plugin connects to `https://economi.co/mcp/claude` after the user signs in and chooses
the business it may use. Someone without a business can open the TinyCRM Studio demo or create
a business while connecting.

## Ground rules

1. **Pick the business first.** Call `businesses` to find the business the user means and the
   permissions this connection has. Pass its slug as `business` on every later call except
   `vendor_catalog`, which is connection-wide and takes none. Before the
   first write, say which business you are writing to. To experiment, use the demo or a
   disposable business, never the user's real books.
2. **Read before you write.** The read tools (`business`, `parties`, `subjects`, `contracts`,
   `ledgers`, `reports`, `documents`, `events`, `measures`, `targets` and the rest) change nothing.
   Look for an existing party, contract or account before creating one.
3. **Describe, then execute.** `catalog {action: "list"}` lists the commands this connection
   can run; `catalog {action: "describe", name}` returns one command's input schema. Run it with
   `commands {action: "execute", name, input, effective_at, idempotency_key}`. `effective_at` is
   a UTC instant ending in `Z`; `idempotency_key` is stable for one intent. A command that
   cites a stored source document (its describe output names `sourceDocumentKinds`) also takes
   `source_document_id` beside `input`. After an uncertain response, run the same command again
   with the same key: it returns the original receipt rather than recording the fact twice.
   `command_receipt` reads a receipt back by its `command_id`. A `no_change` result is a
   successful no-op.
4. **Never invent a number.** Amounts, dates, prices and counterparties come from the user's
   evidence: a signed agreement, a receipt, a bill, a bank line or the user's own statement.
   Ask for what is missing. Money is a string of integer minor units with a named currency:
   `"4900"` is USD 49.00. When reporting, scale once by the ledger's `decimals` from
   `ledgers {action: "get", ledger_id}`.
5. **Refusals are information.** A refusal names the rule it applied. Read its `code` and
   `message` and fix the input; never change the economics to get around it.
6. **Report what the books say.** After recording, read the result back and show the user the
   statement, claim or balance that proves it, as a table in the reply.

## What this connector does and does not do

Commands here record facts into the user's books and can reverse a recorded entry. Recording a
payment describes money that already moved elsewhere; recording an incorporation describes one
that already happened. Nothing here moves money, signs an agreement, files taxes, or buys or
cancels a plan.

Commands that email people outside the business, turn on automatic customer email, create
public links, cancel the Economico subscription or accept a billing warning are not offered
here. When the user asks for one, say it is in the full setup at `https://economi.co/connect/`
and carry on with the bookkeeping.

Automatic invoice, reminder or receipt email the founder may have turned on in the full setup
can still run when this connector records the invoice or payment it belongs to, and the invoice
link in such an email opens without sign-in (Economico makes a new one if none is live). If the
user asked that a customer not be contacted, stop before recording that customer's invoice or
payment: record it only once the user confirms automatic email is off in the full setup, or
says to record it anyway. Never tell the user an email was or was not sent without a receipt
or report that shows it.

To add a coworker, the owner can call `members_invite` with their email and access (`reader`,
`bookkeeper` or `administrator`). Economico emails them a link; nobody has access until they
accept it. `member_invitations` lists pending invitations and `members_revoke_invitation`
withdraws one.

When a feature is unavailable under the current plan, explain the restriction and give the
pricing link the tool returns. Plans are not bought through this connector.

## Agreements, invoices and bills

Agreements are `rights-v2` contracts. Billing opens a receivable (`1120`) or payable (`2110`);
recognition earns revenue or expense; payment is recorded separately and settles the claim.

1. Create the customer or vendor if absent: `parties.create` with a stable `partyId`, `name`
   and `categories: ["customer"]` or `["vendor"]`. Store the source with `documents.receive`.
2. Create the draft with `contracts.create`, either an inline `definition` with
   `model: "rights-v2"` or a reusable plan made with `templates.create` and bound by
   `templateDocumentId`. Describe the command first; its schema lists every clause field.
   To give a party a role such as customer or investor, put `partyCategories` (for example
   `{"customer": ["customer"]}`) in the `definition`: acceptance adds that category and keeps
   the party's others. `parties.update` with `categories` replaces the whole list.
   A fixed-price service sold to a customer looks like this (USD 800, billed after delivery):

   ```json
   {
     "definition": {
       "model": "rights-v2",
       "name": "Consulting engagement",
       "startsAt": "2026-09-01T00:00:00.000Z",
       "parties": {
         "provider": { "kind": "party", "partyId": "self" },
         "customer": { "kind": "party", "partyId": "cus_example" }
       },
       "clauses": [
         {
           "clauseKey": "consulting",
           "name": "Consulting service",
           "obligorRole": "provider",
           "holderRole": "customer",
           "unit": { "unitKind": "currency", "unitCode": "USD", "decimals": 2 },
           "satisfactionTiming": "delivery",
           "settlement": { "timing": "on_activity", "currency": "USD", "amountMinor": "80000", "dueDays": 30 },
           "ledgerMapping": { "recognitionAccountCode": 4210 }
         }
       ]
     },
     "sourceDocumentIds": ["<source document id>"]
   }
   ```

   When the work is delivered, bill it with `contracts.record_v2`: `contractId`, `clauseKey`,
   `operation: "draw"`, `amountMinor: "80000"`, a `dueDate`, `effectiveAt`, a `sourceFactId`
   and `evidence` naming the delivery and the invoice.

   For a purchased vendor service, bind the roles `vendor` and `self`, set
   `"obligorRole": "vendor"`, `"holderRole": "self"`, and
   a `recognitionAccountCode` with `expenseFunction` (for example `5210` with
   `"cost_of_revenue"` for production hosting, `5310` with `"general_and_administrative"` for
   software).
3. Accept the draft with `contracts.accept`: `contractId`, its current `expectedDocumentId`,
   `expectedStatus: "draft"`, the evidenced acceptance time, a stable `sourceFactId` and
   `evidence: {"acceptance": [{"kind": "signed_doc", "ref": "<agreement evidence>"}]}`.
4. Run the economics:
   - `contracts.sweep_due` (`asOf`, optional `limit`) runs everything due by `asOf` across
     the whole business, not one agreement: scheduled billing, ratable recognition, accruals,
     vesting and expirations. Tell the user that before running it, then report its `executed`,
     `halted` and `findings`; when `nextDueAt` is at or before `asOf`, more is due, so run it
     again. If a missing rate halts a clause, resume it with `contracts.resume_flow`.
   - `contracts.record_v2` records usage and delivery draws, grants, holds and closures.
   - `contracts.record_position` and `contracts.record_governance` record financing and
     ownership events.
   - `contracts {action: "overview", contract_id}` and
     `reports {action: "run", kind: "activity_claims"}` show live state and open claims.
5. Amend cleanly: preview with
   `contracts {action: "amend_preview", contract_id, effective_at, patch}`, then commit with
   `contracts.amend_v2` using the preview's version and hash. Fix an account or expense
   function without a legal change with `contracts.reclassify_mapping`.

## Payments

Find the open claim in `reports {action: "run", kind: "activity_claims"}` and keep its
`claimId` and `component`. Reuse the evidenced bank or card account, or register it with
`accounts.register` after checking `accounts {action: "list"}`. Record the payment with
`payments.record`: the account's `financialAccountId`, `direction: "in"` for a
customer receipt, `"out"` for a vendor payment, the amount and currency, `partyId`,
`effectiveAt`, a stable `sourceFactId`, evidence, and
`allocations: [{"claimId", "component", "amount"}]`. For a payment with a processor fee use
`payments.process`; for a move between two company accounts use `payments.transfer`. Read the
claim back to show it partly or fully settled.

## Prove the books

Run the income statement, balance sheet and claims reports for the period the user asked about
(`reports {action: "run", kind}`; the tool lists the kinds and their parameters). Explain profit
from earned revenue less recognized expense, and cash from actual receipts and payments; unpaid
invoices and bills explain the difference. Say what is still unknown.

## Specialist skills

| The user wants to… | Skill |
|---|---|
| set up the company, owners, cap table, banks, cards or wallets | `setup-company` |
| run deals, customer agreements, billing and collections | `manage-sales` |
| record vendor agreements, bills, receipts and reimbursements | `manage-vendors` |
| record employees, contractors and payroll runs | `manage-people` |
| track candidates and close hires | `hiring` |
| run a round, close SAFEs, notes or priced rounds | `fundraise` |
| set goals, KPIs, quotas, budgets and custom views | `plan-and-track` |
| draft a monthly investor update from the books | `investor-update` |
