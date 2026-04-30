---
title: Managing Clients
excerpt: Add, edit, and configure the clients connected to your hub.
---
# Managing Clients

The **Clients** screen is the home base of Agency Hub. Every client site you have a connection with shows up here, with status, current plan, hours used this period, last sync time, and an open ticket count. Click a client to drill into a single-client detail view (the same `page-dashboard.php` template, switched by URL).

## Client list columns

| Column | What it shows |
|---|---|
| **Name** | Client display name (link to detail view) |
| **Site URL** | Outbound link to the client's WordPress site |
| **Plan** | Currently attached care plan |
| **Hours** | Used / allotted in current billing period |
| **Tickets** | Open ticket count |
| **Last Sync** | Timestamp of the most recent successful push |
| **Status** | `active`, `paused`, or `archived` |

Use the search box and status filter at the top of the list to narrow down. A **nonprofit filter** dropdown (All clients / Paying only / Nonprofit only) sits alongside the status filter. Clients flagged as nonprofits show a **Nonprofit** badge next to their name in the list and on the detail view header.

## Client detail view

The detail view groups everything about one client onto a single screen:

- **Overview** — name, site URL, contact email, status
- **API Key** — generate / regenerate (see [Connecting Agency to Client](/docs/connecting-agency-to-client))
- **Plan** — attach a care plan, override services / addons / start date
- **Hours pool** — live calculation of allotted vs used in the current billing period
- **Time logs** — list of time entries that fall within the current period
- **Tickets** — thread of open and closed tickets for this client
- **Quick links** — buttons that appear on the client's care plan page
- **Sync** — manual **Sync Now** button + auto-sync toggle
- **Integrations** — per-client Nifty project + list mapping (when the `nifty-mapping` flag is on)
- **Client plugin settings** — push-down toggles like `replace_dashboard_link` and `hide_from_plugin_list`

## Nonprofit clients

Mark a client as a nonprofit to track discounted billing and the implied donation. The flag is set from **Add Client** or the client detail view (**Nonprofit organization** checkbox).

When **Nonprofit organization** is checked, an **Apply discount** sub-section appears with two options:

- **Percent** — discount as a percentage of the plan price (capped at 100%)
- **Fixed amount** — flat dollar amount off per billing cycle (capped at the plan price)

If the client has a priced plan and a discount is applied, the detail view shows three lines under the plan summary:

- **Plan price** — the plan's full price per cycle
- **Nonprofit pays** — the discounted amount per cycle and annualized
- **Donating** — the implied donation per cycle and annualized

Annualization uses the plan's billing cycle (`monthly` × 12, `quarterly` × 4, `biannual` × 2, `annual` × 1). Donation values are recalculated on every page load from the live plan price — there is no stored donation total.

Clients without `is_nonprofit`, without a discount, or without a priced plan show no donation lines.

## Client status

- **Active** — included in scheduled auto-syncs and reports.
- **Paused** — sync is skipped, but data is preserved. Use this for retainers on hold.
- **Archived** — client is hidden from the default list. Use the status filter to find them.

## Quick links

Quick links appear as buttons on the client's care plan page — typically used for owner's manuals, monthly reports, or knowledge-base articles. Each quick link has a **label** and a **URL** and is stored in the `ah_quick_links` table per client. They sync along with the rest of the payload.

To add one:

1. On the client detail view, scroll to **Quick Links**.
2. Click **Add Link**, enter a label and a URL, click **Save**.
3. Run **Sync Now** (or wait for the next scheduled sync) to push it to the client side.

## Push-down client plugin settings

These options live on the client detail view and are sent in every sync payload. They take effect on the client side as soon as the next sync runs.

| Setting | Effect on client site |
|---|---|
| **Replace dashboard link** | Replaces the standard **Dashboard** menu link with a direct link to **Care Plan**. |
| **Hide from plugin list** | Removes the plugin from **Plugins → Installed Plugins** for everyone except super admins. |

## Editing a client

Most fields can be changed inline from the detail view. Partial updates only touch the fields you change — unrelated fields are preserved.

## Deleting a client

Delete is a hard delete: it removes the row from `ah_clients`, the API key, and any quick links. Time logs and tickets that referenced the client become orphaned. Prefer **Archived** status for retired clients you might revisit.