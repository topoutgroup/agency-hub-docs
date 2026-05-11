---
title: SuiteDash & WP Umbrella
excerpt: >-
  Two API-key integrations — SuiteDash for invoicing, WP Umbrella for site
  monitoring.
---
# SuiteDash & WP Umbrella

These two integrations are grouped because they share a similar setup pattern (single API key) and similar limitations (read-only on the agency hub side).

## SuiteDash

SuiteDash is an all-in-one client portal and billing platform. The hub imports invoices and recurring billing items so you can correlate retainer hours with billing reality.

### Connecting

1. In SuiteDash, generate an API key under **Tools → Integrations → API**.
2. Open **Agency Beta → Settings → Billing Integrations → SuiteDash**.
3. Paste the key and click **Connect**.

### What gets imported

- Invoices (status, amount, due date)
- Recurring billing schedules
- Customer records (used to match to existing clients by email)

Imported invoices appear under **Reports → Billing** alongside the hub's hours-utilisation data.

### Mapping a client to a SuiteDash customer

The **SuiteDash** panel on the client detail view exposes a customer search box. Once mapped, the SuiteDash invoice list and recurring schedule for that customer is shown inline.

### Disconnecting

Delete the API key. Imported invoice records are preserved.

## WP Umbrella

WP Umbrella is a WordPress maintenance and uptime monitor. The hub imports its **process logs** — the work records WP Umbrella generates when it runs scheduled updates / backups / scans.

### Connecting

1. In WP Umbrella, generate an API key under **Settings → API**.
2. Open **Agency Beta → Settings → Billing Integrations → WP Umbrella**.
3. Paste the key and click **Connect**.
4. Map each Agency Beta client to its corresponding WP Umbrella project.

### What gets imported

- **Process logs** — plugin / theme / core update events, backups, security scans. Each is created as a time log row in `ah_time_logs` with `source = 'wp_umbrella'`. The default minute count is configurable per process type.

### What's NOT imported

- **Custom Works** — WP Umbrella's manually-entered support time. Their custom works endpoint is **write-only**: you can post entries to WP Umbrella from elsewhere, but you cannot fetch them back. Custom works recorded in WP Umbrella will not appear in the hub.
  
  Workaround: log support time directly in Agency Beta (see [Hours Pool & Time Logs](/docs/hours-and-time-logs)). The hub is the source of truth for support time anyway.

### Re-import

The **Re-import** button on the WP Umbrella row pages back through every process log for the past 12 months and applies dedup. Use it after fixing a project mapping or after a long disconnection.

### Pagination & error handling

The importer pages through results and tolerates per-page failures. Errors are logged to the audit log; the import continues for the remaining pages.

### Disconnecting

Delete the API key. Imported process logs remain in `ah_time_logs`.