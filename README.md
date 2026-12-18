# Economico for Claude

Economico is the custom ERP for founders who build with agents: an ERP shaped like your
business, not your business bent to fit an ERP. Claude records what you charge, what each
customer agreed to, what they used and what it costs to serve them, as real double-entry books.
Financial statements, cash, burn, runway and revenue all come from that one record. Ask what
your burn is, then ask which customer, agreement or assumption changed it.

**Connect Economico and open TinyCRM Studio** from the connection screen to explore a fictional
SaaS company's books before bringing your own. You can also connect an existing business or
create a new one. You choose the business the plugin may use.

![Recurring revenue, burn and runway in the TinyCRM demo](./assets/screenshots/saas.png)

Try: “Show recurring revenue, burn and runway for September 2026.”

![Overdue customer invoices in the TinyCRM demo](./assets/screenshots/receivables.png)

Try: “What do customers still owe us as of October 22, 2026?”

![Founder ownership and outstanding financing in the TinyCRM demo](./assets/screenshots/ownership.png)

Try: “Show the cap table before October 22, 2026.”

## What it can and cannot do

The plugin connects to `https://economi.co/mcp/claude` with OAuth. Through it Claude reads your
books, records into them and can reverse a recorded entry, imports from a Stripe account you
connected, and emails an invitation to a coworker you name.

It does not itself email your customers or other businesses, create public links, move money,
buy or cancel plans, sign agreements or file taxes. Invoicing by email, shared report links and
paid plans are in the full setup at [economi.co/connect](https://economi.co/connect/).
Automatic invoice, reminder or receipt email you turn on there also runs when this plugin
records the invoice or payment, and its invoice links open without sign-in. Burn and runway
depend on the records and assumptions supplied.

The skills are in this plugin, and the connector serves the same skills over MCP: `economico` (the books, agreements, payments and reports),
`setup-company`, `manage-sales`, `manage-vendors`, `manage-people`, `hiring`, `fundraise`,
`plan-and-track` and `investor-update`.

Support: [github.com/economico/claude-plugin/issues](https://github.com/economico/claude-plugin/issues).
Privacy: [economi.co/privacy](https://economi.co/privacy/).
