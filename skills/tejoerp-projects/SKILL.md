---
name: tejoerp-projects
description: >-
  Project status from TejoERP: which projects are red, yellow or green and why, progress, budget and what is spent, stories,
  procurement (material received, pending, overdue, not ordered), and the user's own tasks. Use for "which projects are red", "status
  of all projects", "how far is project …", "is … over budget", "procurement status of our projects", "which material is pending for
  project …", "show my tasks", "what is overdue for me", or a project summary for a review meeting.
---

# TejoERP projects and tasks

| Question | Tool |
|---|---|
| All projects at a glance, red / yellow / green | `list_projects`; `counts` has the number per colour |
| Only the red ones, one manager's, one customer's | `list_projects` with `color`, `manager`, `customer_name` or `state` |
| One project: progress, reasons, dates, budget by department | `get_project` with the id from `list_projects` |
| Material of the projects: received, pending, overdue, not ordered, PO and bill amounts | `get_project_procurement_status`; `items` = `overdue` or `not_ordered` for only those |
| "My tasks" | `list_my_project_tasks` for work in projects **and** `read_app_data` with the call `app-daily-task/view-task-list-v1` for the other tasks: calls, visits, follow-ups (`for_today`: 1 for today only) |
| What is overdue for me | `list_my_project_tasks` with `overdue_only` |

## Reading the figures

- The colour is TejoERP's own project health: red = Critical, yellow = Watch, green = Healthy. It weighs schedule 40, cost 30,
  delivery 20 and data quality 10. Never judge a colour yourself.
- A project is red as soon as its date has passed, something in it is overdue, or the budget is nearly used up or crossed.
- Yellow is often missing data (no customer, order, budget or planned hours). Say so: that is not a delay.
- `progress_percent` is the share of completed tasks. A project without tasks shows 0.
- Budget figures are missing when the user may not see them. Say that; do not estimate.
- Procurement: items are counted, not their quantities, because units differ. `totals` covers only the projects of the page. A
  `bom_note` means the BOM may ask for too much: pass it on. Required minus ordered is `not_ordered`; that needs a purchase order.
- If there is a `note`, not all projects are counted: ask for a manager, a customer or a state.

## Answering

- **Overview:** first the counts, then the red projects in a table with progress, budget used and the main reason, then the yellow
  ones in one line each. At most ten rows, then offer the rest.
- **Tasks:** group by overdue, today, this week and later. Show project, title, status and due date.
- Point out what the user can act on, such as the task that is late longest or the project furthest over budget.
- These tools only show. Tasks, dates and budgets are changed in TejoERP.
- Something needed from a colleague by a date is an Ask, not a task: use the skill `tejoerp-asks`.
