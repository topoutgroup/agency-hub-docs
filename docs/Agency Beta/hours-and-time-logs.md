---
title: Hours Pool & Time Logs
excerpt: Log time, track the hours pool, and surface a task log on the client side.
---
# Hours Pool & Time Logs

The hours pool is the headline number on every client's care plan page: **3.5 of 5 hours used this month**. It's recalculated live from your time entries — no counter is stored, and you never need to manually reset anything at the start of a new period.

## How the hours pool is calculated

1. Look up the client's plan and start date.
2. Step forward from the plan start in billing-cycle-sized chunks until "today" lands inside one — that's the **current billing period**.
3. Add up the minutes from all time entries dated inside that range.
4. Divide by 60 to get **used hours**.
5. **Allotted minus used** = remaining (never goes below zero).

Because the pool is always recomputed from your raw entries, you can edit, delete, or import time at any time and the headline number stays accurate.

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

Imports are deduplicated automatically — re-running an import is always safe and never creates double entries.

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