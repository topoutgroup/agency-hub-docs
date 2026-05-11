---
title: Sync
excerpt: How and when the agency hub pushes data to client sites.
---
# Sync

Sync is the process of building a JSON payload of plan + hours + task log + quick links + review link, and POSTing it to the client site at `/wp-json/agency-client-view/v1/sync`. The client side validates the API key, replaces its `acv_plan_data` option with the payload, and renders the new state on the next admin page load.

## Settings

Open **Agency Beta → Settings → Sync** to set the global defaults:

| Setting | Default | Notes |
|---|---|---|
| **Auto-sync schedule** | Daily | Choose hourly / daily / weekly |
| **Auto-sync time** | 03:00 | Site time zone |
| **Retry on failure** | On | If a push fails, retry on the next cron tick |
| **Concurrency** | 1 | Number of clients pushed at once |

When you save these settings, `AH_Sync::reschedule()` clears the existing `ah_cron_sync` event and re-registers it with the new interval.

## Per-client auto-sync

Every client has an **Auto-sync** toggle on the detail view. The cron job loops `ah_clients` for `auto_sync = 1` and calls `push_to_client()` for each. Turn this off to pause syncs for one client without changing global settings.

## Manual sync

From the client detail view, click **Sync Now**. The button hits the `wp_ajax_ah_sync_client` AJAX handler, which builds the payload and posts it synchronously. You see the result — success, an HTTP error, or a connection error — right in the UI.

Use manual sync after:

- Editing a plan, services, or addons
- Logging time you want the client to see immediately
- Replying to or closing a ticket
- Adding or editing quick links
- Toggling **Replace dashboard link** or **Hide from plugin list**

## What's in a sync payload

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

## Sync vs scheduled cron

The scheduled cron is `ah_cron_sync`. Its callback `AH_Sync::run_scheduled_sync()`:

1. Loops every active client with `auto_sync = 1`.
2. For each, builds the payload and calls `wp_remote_post()` to the client's sync endpoint.
3. Logs success/failure to the audit log.
4. Captures errors to Sentry with a `sync` context.

If you rely on real-time updates rather than scheduled ones, use a system cron (`wp cron event run --due-now`) on a tighter interval, or just rely on **Sync Now** when you make changes.

## Push fails — what now?

- **HTTP 401** — the API key on the client side is missing or doesn't match the hub's hash. Regenerate.
- **HTTP 404** — client URL is wrong, or the REST namespace is blocked.
- **HTTP 5xx** — client site is broken; check WP error logs there.
- **No response** — firewall, DNS, or the client site is down.

Failures don't block the rest of the cron run; the loop continues.