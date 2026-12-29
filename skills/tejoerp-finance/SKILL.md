---
name: tejoerp-finance
description: >-
  Finance figures of the company from TejoERP, view only: money to receive from customers, money to pay to suppliers, and profit
  and loss. Use for "who owes us money", "outstanding of …", "receivables older than 90 days", "what must we pay this week",
  "how much do we owe …", "profit this quarter", "compare with last year", or a finance summary for a meeting.
---

# TejoERP finance

| Question | Tool |
|---|---|
| Who owes us, overdue and ageing | `get_receivables`; `by="invoice"` for the invoices of one customer |
| Invoices of a period, paid or unpaid | `list_sales_invoices`; `invoiced` and `open` are the totals of all that match |
| What we owe, what falls due | `get_payables`; `due_until` = the last day asked for, it includes everything already overdue |
| Profit or loss of a period | `get_profit_and_loss`; `compare` = `previous_period` or `previous_year`; `ledgers` only when asked for details |

## Reading the figures

- The total figures and `ageing` are for the whole company. `matching` is for the filters. Never add up a page of rows: use these.
- `ageing` counts from the invoice date, `overdue_days` from the due date. Say which one you use.
- "This week", "this quarter", "last month": work out the dates, and show them in the answer. Quarters follow the financial year.
- Profit and loss works inside one financial year. If the answer says `shortened`, ask for the other year separately.
- If there is a `warning`, or an amount is null (not calculated yet), say so next to the profit.
- The figures are those booked in TejoERP so far. A month whose bills are not booked yet shows too much profit.

## Answering

- Start with the one figure asked for, with currency and date. Then at most ten rows, largest first.
- Point out what stands out: one customer with a large share, amounts over 90 days, a cost that grew more than sales.
- Give figures, not tax, investment or legal advice.
- These tools only show. Payments, receipts and reminders are done in TejoERP; say so if the user asks for them.
- `access_denied`: the user's TejoERP account may not see this. Do not try to work the figure out from other tools.
