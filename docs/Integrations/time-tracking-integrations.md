---
title: Time Tracking (Harvest, Toggl, Clockify)
excerpt: Pull time entries from Harvest, Toggl, or Clockify into client hours pools.
---
# Time Tracking Integrations

If your team tracks time outside Agency Beta, connect one or more of Harvest / Toggl / Clockify so entries are pulled into `ah_time_logs` automatically. Once imported, they count toward each client's hours pool the same way manual entries do.

All three integrations dedupe on `external_source` + `external_id`, so re-running an import never creates duplicates.

## Harvest

Harvest is the most full-featured option — OAuth, native client + project objects, billable / non-billable distinction.

### Connecting

1. Open **Agency Beta → Settings → Time Tracking → Harvest**.
2. Click **Connect Harvest**.
3. On Harvest's OAuth screen, choose the account if you have multiple and approve.
4. After approval, Harvest redirects back to the hub with the auth code; the hub exchanges it for tokens.

### Mapping a client

On the client detail view, the **Harvest** panel lets you pick a **Harvest client** from a dropdown. Once mapped, the importer pulls every billable time entry tagged to that Harvest client.

### What gets imported

- Billable time entries only (configurable to include non-billable)
- Date, hours (→ minutes), notes, project name
- Source = `harvest`; external ID = Harvest entry ID

### Auto-import schedule

The `ah_cron_time_import` event runs every 4 hours and pulls every Harvest entry created or updated since the last successful run. Use **Re-import** on the row to backfill from the start of the year.

## Toggl

Toggl Track works at the **workspace** level. The hub imports time entries by workspace + project.

### Connecting

1. In Toggl, copy your **API token** from **My Profile → API Token**.
2. Open **Agency Beta → Settings → Time Tracking → Toggl**.
3. Paste the API token and click **Connect**.
4. Choose the workspace from the dropdown that loads.

### Mapping a client

On the client detail view, the **Toggl** panel lets you map the client to a **Toggl project**. The importer scopes its query to entries on that project.

### What gets imported

- Time entries on the mapped project
- Description, duration (→ minutes), tags, start time
- Source = `toggl`; external ID = Toggl entry ID

## Clockify

Clockify is the closest analogue to Toggl in terms of API shape. Workspace-scoped, project-scoped imports.

### Connecting

1. In Clockify, copy your **API key** from **Profile → API**.
2. Open **Agency Beta → Settings → Time Tracking → Clockify**.
3. Paste the key and click **Connect**.
4. Choose the workspace.

### Mapping a client

On the client detail view, map the client to a **Clockify project**. The importer pulls entries from that project for that workspace.

### What gets imported

- Time entries on the mapped project
- Description, duration (→ minutes), tags, start time
- Source = `clockify`; external ID = Clockify entry ID

## Choosing one

If your team already uses one of these, connect that one. If you're starting fresh and want the deepest integration with Agency Beta, **Harvest** is the most fully-modeled — it has a native concept of clients that mirrors the hub's structure.