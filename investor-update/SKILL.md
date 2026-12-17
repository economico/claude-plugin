---
name: investor-update
description: "Draft a monthly investor update in Economico from Claude: MRR, revenue, burn, cash, runway, highlights, lowlights and asks, read from the live books and saved as a checked report."
---

# Monthly investor update

Follow the `economico` skill for choosing the business and evidence. Do not record accounting
entries while drafting unless the user asks to update the books first.

1. **Read the numbers.** Read `business {action: "get"}` and run the SaaS metrics, income
   statement, balance sheet and cap table reports for the month
   (`reports {action: "run", kind}`), plus `targets {action: "read", id}` for active targets.
   Name gaps and unclosed items instead of inventing figures.
2. **Build the report.** Start from the `investor_update` structure in
   `report_format {action: "guide"}` with a `month` parameter, and read
   `report_sql {action: "schema"}` for the tables. Put the user's highlights, lowlights and asks
   in a text block beside the KPI, chart and table blocks.
3. **Check and save.** Validate with `report_format {action: "check", definition}` and preview
   with `reports {action: "preview", definition, params}` for the month; fix any SQL or empty
   chart. Save it with `report_definitions.publish`, which keeps it inside the business.
4. **Reply** with the headline figures as a table and the saved report's id and version. The
   update goes to investors from the user's own email; a public share link is not offered by
   this connector.
