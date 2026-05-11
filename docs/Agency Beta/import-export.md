---
title: Import / Export
excerpt: Back up your workspace, restore from a snapshot, or migrate from another tool.
---
# Import / Export

The **Settings → Import/Export** page is your insurance policy. Use it to take a snapshot of every Agency Beta setting and record before a migration, a major change, or any risky update.

## What gets exported

A full export contains:

- All clients (raw API keys stay on the source workspace for safety)
- All plans, including services and addons
- All time entries
- All tickets, replies, and attachments (attachments referenced by URL, not embedded)
- All quick links
- All workspace settings
- Integration connection settings (tokens are encrypted before export)
- Announcements

The export is a single JSON file, downloadable as `.json` or `.zip`.

## Exporting

1. Open **Settings → Import/Export**.
2. Click **Download Export**.
3. Save the file somewhere safe — it contains client emails and integration tokens.

## Importing

1. Open **Settings → Import/Export** on the destination workspace.
2. Click **Choose File** and pick the export file.
3. Choose the import mode:
   - **Merge** — add new records; update existing records by ID
   - **Replace** — wipe existing data first, then import everything
4. Click **Import**.

The import reports a summary of records added / updated / skipped.

## Migrating from another tool

The sequence:

1. Make sure you have an Agency Beta workspace ready on the destination.
2. Export from your source.
3. Import into Agency Beta in **Replace** mode if it's a fresh workspace, or **Merge** if you've already started adding data.
4. Regenerate API keys for each client. Existing clients won't connect with old keys until you re-paste the new key on each client site.
5. Re-test the connection on each client.

## Export safety

- The export contains tokens for billing and time-tracking integrations. Treat the file like a password.
- Raw API keys are **not** in the export. Plan to rotate them after import.
- If you only need to back up plan templates, use **Plans → Export Selected** for a smaller snapshot.

## Per-section import

If you only want to migrate plans, or only the audit log, the import screen lets you pick which sections to include. This is useful for staging → production promotions where you want the new plan templates without overwriting live client data.
