---
title: Install Agency Hub
excerpt: Install and activate the hub plugin on your agency's WordPress site.
---
# Install Agency Hub

Agency Hub is the dashboard side of the plugin pair. Install it on the WordPress site you control — typically your agency's main site or a dedicated portal site. You only install it once.

## Requirements

| Component | Minimum |
|---|---|
| WordPress | 6.0 |
| PHP | 7.4 (8.1+ recommended) |
| Tested up to WP | 6.9.4 |
| MySQL / MariaDB | Whatever WordPress requires |
| Outbound HTTPS | Required — the hub pushes data to client sites and pulls from billing/time-tracking APIs |
| Cron | Standard WP-Cron is fine; a real system cron is recommended for predictable sync timing |

## Install from a ZIP

1. Download the latest `agency-hub.zip` release.
2. In WP Admin, go to **Plugins → Add New → Upload Plugin**.
3. Choose the ZIP and click **Install Now**.
4. Click **Activate Plugin**.

A new top-level menu, **Agency Hub**, appears in the sidebar.

## Install via WP-CLI

```bash
wp plugin install /path/to/agency-hub.zip --activate
```

## What activation does

On first activate the plugin runs `AH_Activator::create_tables()`, which creates the following custom tables (prefixed with your `$wpdb->prefix`):

- `ah_clients`
- `ah_plans`, `ah_plan_services`, `ah_plan_addons`
- `ah_time_logs`
- `ah_tickets`, `ah_ticket_replies`, `ah_ticket_attachments`
- `ah_quick_links`

It also seeds the default settings used by the **Settings** page.

## First-run checklist

After activation:

1. Open **Agency Hub → Settings → General** and confirm your agency name, time zone, and contact email.
2. Open **Agency Hub → Settings → Sync** and pick a default sync schedule.
3. Open **Agency Hub → Settings → Branding** if you want to customise the look of the client-side care plan page.
4. (Optional) Open **Settings → Billing Integrations** or **Time Tracking** to connect external services.
5. (Optional) Open **Agency Hub → Extensions** to enable bundled extensions — for example the **Security Audit** extension that powers the audit log.

You are now ready to [install the Agency Client View plugin](/docs/install-client-view) on a client site.

## Updating

The hub auto-updates from your configured release channel. Open **Agency Hub → Settings → Security** and set:

- **Update channel** — stable (default), beta, or off
- **Live updates** — turn on to receive non-breaking releases automatically