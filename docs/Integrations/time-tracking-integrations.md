---
title: Time Tracking (Harvest, Toggl, Clockify)
excerpt: Pull time entries from Harvest, Toggl, or Clockify into client hours pools.
---
# Time Tracking Integrations

If your team tracks time outside Agency Beta, connect one or more of Harvest / Toggl / Clockify so entries are pulled in automatically. Once imported, they count toward each client's hours pool the same way manual entries do.

All three integrations dedupe automatically, so re-running an import never creates duplicates.

## Harvest

Harvest is the most full-featured option — OAuth, native client + project objects, billable / non-billable distinction.

### Connecting

1. Open **Agency Beta → Settings → Time Tracking → Harvest**.
2. Click **Connect Harvest**.
3. On Harvest's OAuth screen, choose the account if you have multiple and approve.
4. Approve the scopes Harvest asks for. Agency Beta finishes the connection on its end — no further steps.

### Mapping a client

On the client detail view, the **Harvest** panel lets you pick a **Harvest client** from a dropdown. Once mapped, the importer pulls every billable time entry tagged to that Harvest client.

### What gets imported

- Billable time entries only (you can opt to include non-billable)
- Date, hours, notes, project name
- Each entry is tagged with Harvest as the source so you can tell it apart from manual entries

### Auto-import schedule

Time-tracking imports run every 4 hours by default and pull every entry created or updated since the last run. Use **Re-import** on the integration row to backfill from the start of the year.

## Toggl

Toggl Track works at the **workspace** level. Agency Beta imports time entries by workspace and project.

### Connecting

1. In Toggl, copy your **API token** from **My Profile → API Token**.
2. Open **Agency Beta → Settings → Time Tracking → Toggl**.
3. Paste the API token and click **Connect**.
4. Choose the workspace from the dropdown that loads.

### Mapping a client

On the client detail view, the **Toggl** panel lets you map the client to a **Toggl project**. The importer scopes its query to entries on that project.

### What gets imported

- Time entries on the mapped project
- Description, duration, tags, start time
- Each entry is tagged with Toggl as the source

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
- Description, duration, tags, start time
- Each entry is tagged with Clockify as the source

## Choosing one

If your team already uses one of these, connect that one. If you're starting fresh and want the deepest integration, **Harvest** is the most fully-modeled — it has a native concept of clients that mirrors Agency Beta's structure.