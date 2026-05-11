---
title: Sync
excerpt: How and when Agency Beta pushes data to client sites.
---
# Sync

Sync is how Agency Beta keeps each client's care plan page up to date. We bundle the plan, hours, task log, quick links, and review link and post the package to the client site. The client plugin checks the API key and refreshes the dashboard the next time someone loads their admin.

## Settings

Open **Agency Beta → Settings → Sync** to set the global defaults:

| Setting | Default | Notes |
|---|---|---|
| **Auto-sync schedule** | Daily | Hourly, daily, or weekly |
| **Auto-sync time** | 03:00 | Your workspace time zone |
| **Retry on failure** | On | If a push fails, we try again on the next run |
| **Concurrency** | 1 | How many clients are pushed at once |

Saving these settings reschedules the background job on the new cadence — no manual restart needed.

## Per-client auto-sync

Every client has an **Auto-sync** toggle on the detail view. The scheduled job only pushes to clients with this turned on. Switch it off to pause syncs for one client without changing your global settings.

## Manual sync

From the client detail view, click **Sync Now**. We build the payload and push it on the spot. You see the result — success, a server error, or a connection error — right in the UI.

Use manual sync after:

- Editing a plan, services, or addons
- Logging time you want the client to see immediately
- Replying to or closing a ticket
- Adding or editing quick links
- Toggling **Replace dashboard link** or **Hide from plugin list**

## What's in a sync payload

The exact shape is a JSON document with a small set of top-level keys:

```json
{
  "client_id": 42,
  "agency_name": "TopOut Group",
  "plan": {
    "name": "Standard Care",
    "billing_cycle": "monthly",
    "start_date": "2026-01-15",
    "end_date": null,
    "minimum_term": "12 months"
  },
  "services": ["Weekly Software Updates"],
  "addons_available": ["Website Hosting"],
  "hours": { "allotted": 5, "used": 2.5, "remaining": 2.5 },
  "quick_links": [{ "label": "Owner's Manual", "url": "https://..." }],
  "task_log": [
    { "month": "April", "description": "Plugin updates", "type": "Support Time", "minutes": 40, "date": "2026-04-01" }
  ],
  "review_link": "https://g.page/r/...",
  "synced_at": "2026-04-29T10:00:00+00:00"
}
```

## Scheduled vs on-demand

Agency Beta runs the scheduled sync in the background. For each active client with auto-sync on, we build the payload, push it to the client site, and log success or failure to the audit log. Failures are reported to your error tracker if you have one connected.

If you need updates faster than the schedule allows, use **Sync Now** when you make a change. The scheduled run is meant as a safety net, not the primary way to keep clients current.

## Push fails — what now?

- **Authentication error** — the API key on the client side is missing or no longer matches. Regenerate it from the client detail view.
- **Not found** — the client URL is wrong, or the companion plugin isn't installed.
- **Server error** — the client site is having problems; check it directly.
- **No response** — firewall, DNS, or the client site is offline.

Failures don't block the rest of the run; the next client in the queue still gets pushed.
