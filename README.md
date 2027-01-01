# TejoERP Connector

Lets Claude use TejoERP with your own TejoERP account: everything the TejoERP mobile app can do, and EVA, TejoERP's assistant.

- **Look up:** items and stock, today's work orders, BOMs, purchase orders and requests, sales orders and invoices, leads, quotations, customers, complaints, attendance, leave, expenses, GRN, stock audit, dispatch, projects and more.
- **Change, after your yes:** raise purchase requests, create orders, book production, apply for and approve leave, approve documents, create leads and tasks, send chat messages.
- **Leads:** find, read and change leads, and complete their empty fields from the web when your administrator has turned this on.
- **EVA:** ask EVA and get the answer in Claude.

## Connect

Your company must use TejoERP, and your TejoERP administrator must have turned on the Claude connection.

**Claude on the web, desktop or phone:** add TejoERP Connector from Claude's directory and choose **Connect**.

**Claude Code:**

```
/plugin marketplace add ExpandXSol/tejoClaudePlugin
/plugin install tejoerp-connector@expandx-tejoerp
```

Then run `/mcp` and choose `tejoerp` to sign in.

In the browser:

1. Enter the address you use to open TejoERP, for example `erp.example.com`.
2. Sign in as usual with your own account.
3. Check that the page shows your name and company, and choose **Allow**. Tick **Also allow changes and EVA chat** if Claude may do more than look things up.

Then ask in plain words. No command is needed.

Allow it only when you started connecting yourself. TejoERP never asks for your password inside Claude.

## Good to know

- Claude sees and does only what your own TejoERP account can do in the mobile app.
- The connection ends after 30 days, and at once when you change your password. Then connect again.
- Passwords, sign-in, two-factor and device settings are closed to Claude.
- Photos and files are added in the TejoERP app.

## Example prompts

- "How much CRCA 1.5 do we have in each store?"
- "Which POs from Steel Traders are pending?"
- "Who in my team is on leave this week?"
- "Show invoice SI/26/0123 with its items."
- "Raise a PR from the main store for 20 sheets of CRCA-1.5, needed by 30 January."
- "Ask EVA for the sales of the last three months by customer."

## Privacy

https://tejoerp.com/privacy-policy/
