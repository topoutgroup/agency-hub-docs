---
title: Import / Export
excerpt: Back up your hub, restore from a snapshot, or migrate to a new server.
---
# Import / Export

The **Settings → Import/Export** tab is your insurance policy. Use it to take a snapshot of every Agency Beta setting and dataset before a migration, a major upgrade, or any kind of risky change.

## What gets exported

A full export contains:

- All rows from `ah_clients` (minus the raw `ah_api_key_raw_*` options — those stay on the source server for safety)
- All rows from `ah_plans`, `ah_plan_services`, `ah_plan_addons`
- All rows from `ah_time_logs`
- All rows from `ah_tickets`, `ah_ticket_replies`, `ah_ticket_attachments` (binary attachments referenced by URL, not embedded)
- All rows from `ah_quick_links`
- All `ah_*` settings options
- Integration connection settings (tokens are encrypted before export)
- Announcements

The export file is a single JSON document, downloadable as a `.json` or `.zip`.

## Exporting

1. Open **Agency Beta → Settings → Import/Export**.
2. Click **Download Export**.
3. Save the file somewhere safe — it contains client emails and integration tokens.

## Importing

1. Open **Agency Beta → Settings → Import/Export** on the destination site.
2. Click **Choose File** and pick the export file.
3. Choose the import mode:
   - **Merge** — add new rows; update existing rows by ID
   - **Replace** — wipe existing tables first, then import everything
4. Click **Import**.

The import runs synchronously and reports a summary of rows added / updated / skipped.

## Migrating to a new server

The sequence:

1. Install Agency Beta on the new server and activate it.
2. Export from the old server.
3. Import on the new server in **Replace** mode.
4. Regenerate API keys for each client. Existing clients won't authenticate with old keys until you re-paste the new key on each client site.
5. Re-test the connection on each client (status check).

## Export safety

- The export contains tokens for billing / time-tracking integrations. Treat the file like a password.
- Raw API keys are **not** in the export. Plan to rotate them on the new install.
- If you only need to back up plan templates, use **Plans → Export Selected** for a leaner snapshot.

## Per-table import

If you only want to migrate plans, or only the audit log, the import screen lets you pick which tables to include. Useful for staging → production promotions where you want the new plan templates without overwriting live client data.