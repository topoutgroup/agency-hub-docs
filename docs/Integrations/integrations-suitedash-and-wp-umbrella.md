---
title: SuiteDash & WP Umbrella
excerpt: >-
  Two API-key integrations — SuiteDash for invoicing, WP Umbrella for site
  monitoring.
---
# SuiteDash & WP Umbrella

These two integrations are grouped because they share a similar setup pattern (single API key) and similar limitations (Agency Beta only reads from them — we never write back).

## SuiteDash

SuiteDash is an all-in-one client portal and billing platform. Agency Beta imports invoices and recurring billing items so you can correlate retainer hours with billing reality.

### Connecting

1. In SuiteDash, generate an API key under **Tools → Integrations → API**.
2. Open **Agency Beta → Settings → Billing Integrations → SuiteDash**.
3. Paste the key and click **Connect**.

### What gets imported

- Invoices (status, amount, due date)
- Recurring billing schedules
- Customer records (used to match to existing clients by email)

Imported invoices appear under **Reports → Billing** alongside your hours-utilisation data.

### Mapping a client to a SuiteDash customer

The **SuiteDash** panel on the client detail view exposes a customer search box. Once mapped, the SuiteDash invoice list and recurring schedule for that customer is shown inline.

### Disconnecting

Delete the API key. Imported invoice records are preserved.

## WP Umbrella

WP Umbrella is a WordPress maintenance and uptime monitor. Agency Beta imports its **process logs** — the work records WP Umbrella generates when it runs scheduled updates / backups / scans.

### Connecting

1. In WP Umbrella, generate an API key under **Settings → API**.
2. Open **Agency Beta → Settings → Billing Integrations → WP Umbrella**.
3. Paste the key and click **Connect**.
4. Map each Agency Beta client to its corresponding WP Umbrella project.

### What gets imported

- **Process logs** — plugin / theme / core update events, backups, security scans. Each becomes a time entry on the client, tagged with WP Umbrella as the source. The default minute count is configurable per process type.

### What's NOT imported

- **Custom Works** — WP Umbrella's manually-entered support time. Their endpoint for this is write-only — we can't fetch those entries back into Agency Beta.

  Workaround: log support time directly in Agency Beta (see [Hours Pool & Time Logs](/docs/hours-and-time-logs)). Your workspace is the source of truth for support time anyway.

### Re-import

The **Re-import** button on the WP Umbrella row pulls every process log from the past 12 months and dedupes against what you already have. Use it after fixing a project mapping or after a long disconnection.

### Error handling

If a page of results fails, we log the error to your audit log and continue with the next page — a single bad page doesn't kill the whole import.

### Disconnecting

Delete the API key. Imported process logs remain in your time entries.