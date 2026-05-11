---
title: Hours Pool & Time Logs
excerpt: Log time, track the hours pool, and surface a task log on the client side.
---
# Hours Pool & Time Logs

The hours pool is the headline number on every client's care plan page: **3.5 of 5 hours used this month**. It is calculated entirely from rows in `ah_time_logs` — no separate counter is ever stored, and no manual reset is ever needed at the start of a new period.

## How the hours pool is calculated

1. Look up the client's plan and `plan_start_date`.
2. Walk forward from `plan_start_date` in `billing_cycle`-sized chunks until "today" lands inside one chunk — that's the **current billing period**.
3. Sum `minutes` from `ah_time_logs` for entries whose `log_date` falls in that range.
4. Divide by 60 to get **used hours**.
5. **Allotted minus used** = remaining (clamped to zero).

The calculation lives in `AH_Time_Logs::get_hours_used_this_period()`. Because it always recomputes from raw rows, you can edit, delete, or import time entries at any time and the hours pool stays accurate.

## Logging time manually

1. Open the client detail view.
2. Scroll to **Time Logs** and click **Add Entry**.
3. Fill in:
   - **Date** — defaults to today
   - **Description** — what the work was
   - **Type** — `Support Time` (counts toward the pool) or `Project Time` (informational only — set this on the entry to exclude it from the hours sum)
   - **Minutes**
4. Click **Save**.

New entries appear in the **Task Log** section of the client's care plan page on the next sync.

## Importing time entries

If you connect a time tracking integration under **Settings → Time Tracking**, the hub can pull entries automatically:

- **Harvest** — pulls billable time entries by client
- **Toggl** — pulls time entries by workspace project
- **Clockify** — pulls time entries by workspace project
- **WP Umbrella** — pulls process logs (custom works are write-only on Umbrella's side and cannot be imported)

Imports are deduplicated by `external_source` + `external_id`, so re-running the import is safe.

See [Time tracking integrations](/docs/time-tracking-integrations).

## Time log columns

| Column | Meaning |
|---|---|
| **Date** | The date the work was done; used for billing-period membership |
| **Description** | Free text — shown to the client on their task log |
| **Type** | `Support Time` (counts toward pool) or other categories that don't |
| **Minutes** | Time spent in minutes |
| **Source** | Manual, Harvest, Toggl, Clockify, WP Umbrella |
| **Synced** | Whether this entry has been included in a sync push yet |

## Filtering and reports

The time-logs panel supports a month/year filter and is fully searchable. For multi-client and historical views, use **Agency Beta → Reports** (see [Reports & Announcements](/docs/reports-and-announcements)).

## What the client sees

The client's care plan page renders a **Task Log** section that pulls from the same payload field. Each row shows month, description, type, minutes, and date. Internal-only entries can be excluded by setting the type to `Project Time` (or any non-Support type).