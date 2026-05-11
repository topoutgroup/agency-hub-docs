---
title: Managing Clients
excerpt: Add, edit, configure, and assign contacts to the clients connected to your hub.
---
# Managing Clients

The **Clients** screen is the home base of Agency Beta. Every client site you have a connection with shows up here, with status, current plan, hours used this period, last sync time, and an open ticket count. Click a row to drill into a single-client detail view; click the hover **Edit** action to open the edit form directly.

## Client list columns

| Column | What it shows |
|---|---|
| **Name** | Client display name (link to detail view) |
| **Site URL** | Outbound link to the client's site |
| **Plan** | Currently attached care plan |
| **Hours** | Used / allotted in current billing period |
| **Tickets** | Open ticket count |
| **Last Sync** | Timestamp + status of the most recent push (the table polls every 10 seconds) |
| **Status** | `active`, `inactive`, or `archived` |

Use the search box and filter dropdowns at the top of the list to narrow down. A **nonprofit filter** dropdown (All / Paying only / Nonprofit only) sits alongside the status filter. Clients flagged as nonprofits show a **Nonprofit** badge.

Bulk actions are available from the row-checkbox bar — for example **Disable Auto-sync** across many clients at once.

## Client detail view

The detail view groups everything about one client onto a single screen, organised into tabs:

- **Details** — name, site URL, platform, hosting provider, plan, billing cycle, plan dates, status, nonprofit flag and discount.
- **Notes** — chronological history of internal notes added by your staff.
- **Integrations** — Nifty.pm project + list mapping, plus the per-client override for "allow client to deactivate plugin".
- **Contacts** — multiple contacts per client + claimed email domains (see below).
- **Branding** — per-client logo override.
- **Custom Services** — client-specific services not in the global plan library.
- **Quick Links** — buttons that appear on the client's care plan page.

The view header also exposes:

- **Sync Now** action and auto-sync toggle
- **Get Access Key** / **Regenerate** for the API key (see [Connecting Agency to Client](/docs/connecting-agency-to-client))
- **Provision Admin** / **Deprovision Admin** for emergency access into the client site
- **Edit** and **Delete** under the **More** menu

## Contacts

Most agency clients have several people you correspond with — an owner, a marketing lead, a developer. Agency Beta stores all of them as first-class **client contacts**, so renewal reminders, monthly reports, security alerts, and announcements can fan out to the right humans instead of a single legacy mailbox.

Open the client detail view → **Contacts** tab. The tab has two repeaters:

### Contacts

Each contact has:

| Field | What it does |
|---|---|
| Name | Display name in lists and email salutations |
| Email | Used for outbound mail and inbound matching (see [Email-domain matching](#email-domain-matching)) |
| Role | Free-text label like "Owner" or "Marketing" |
| Phone | Optional |
| Primary contact | One contact per client. Setting a new primary automatically demotes the previous one. |
| Email subscriptions (collapsible) | Per-contact toggles for **Renewal reminders**, **Monthly reports**, **Incident alerts**, **Security alerts**, **Announcements** |

If at least one contact has **Renewal reminders** enabled, renewal mail goes to those contacts. If none are subscribed, Agency Beta falls back to the primary contact, then to the legacy `Client.email`. The same fan-out applies to monthly reports, security alerts, and announcements via their respective toggles.

### Claimed email domains

The second repeater on the Contacts tab claims **email domains** for this client. When inbound mail or a third-party integration looks up "what client does this email belong to?", Agency Beta:

1. Looks for an exact contact email match.
2. Falls back to matching the sender's email domain against the client's claimed domains.
3. Skips public mailbox domains (gmail.com, yahoo.com, icloud.com, proton.me, etc.) — they are never matched.

Add a domain like `acme.com` and any future correspondence from `someone@acme.com` will be associated with that client automatically. One domain can claim multiple emails; one client can claim multiple domains. Only one client can claim a given domain at a time.

### Auto-discovered contacts

Two sources auto-add contacts:

- **Same-domain match** — when a new email matches a claimed domain but isn't already a known contact, Agency Beta adds them as a contact with `source = email_match`.
- **CMS plugin sync** — Agency Client View (WordPress) and Drupal Client View can post the site's user accounts to Agency Beta via `POST /api/agency-hub/v1/contacts/sync`. Discovered users appear with `source = wp_plugin` or `source = drupal_plugin`. Existing fields are never clobbered — only blanks are filled in.

You can promote, edit, or delete any auto-discovered contact freely.

## Nonprofit clients

Mark a client as a nonprofit to track discounted billing and the implied donation. The flag is set from **Add Client** or the **Details** tab (**Nonprofit organization** checkbox).

When **Nonprofit organization** is checked, an **Apply discount** sub-section appears with two options:

- **Percent** — discount as a percentage of the plan price (capped at 100%)
- **Fixed amount** — flat dollar amount off per billing cycle (capped at the plan price)

If the client has a priced plan and a discount is applied, the detail view shows three lines under the plan summary:

- **Plan price** — the plan's full price per cycle
- **Nonprofit pays** — the discounted amount per cycle and annualized
- **Donating** — the implied donation per cycle and annualized

Annualization uses the plan's billing cycle. Donation values are recalculated from the live plan price — there is no stored donation total.

## Plan dates

Every client has a **Plan Start** and **Plan End** date.

- On **Create Client**, **Plan Start** defaults to today and **Plan End** defaults to one year from today.
- Changing **Plan Start** automatically updates **Plan End** to one year later. You can override **Plan End** manually after that.

Renewal reminders are scheduled relative to **Plan End** — e.g. if your team's renewal-reminder lead time is 14 days, mail goes out 14 days before the plan-end date.

## Client status

- **Active** — included in scheduled auto-syncs and reports.
- **Inactive** — sync is skipped, but data is preserved. Use this for retainers on hold.
- **Archived** — client is hidden from the default list. Use the status filter to find them.

## Quick links

Quick links appear as buttons on the client's care plan page — typically used for owner's manuals, monthly reports, or knowledge-base articles. Manage them on the **Quick Links** tab. They sync along with the rest of the payload.

## Push-down client plugin settings

These options live under team settings (and can be overridden per client) and are sent in every sync payload. They take effect on the client side as soon as the next sync runs.

| Setting | Effect on client site |
|---|---|
| **Replace dashboard link** | Replaces the standard **Dashboard** menu link with a direct link to **Care Plan** (WordPress only). |
| **Hide from plugin list** | Removes the plugin from the WP **Plugins** list (or Drupal **Extend** list) for non-superadmin users. |
| **Allow client to deactivate plugin** | Per-client override. Off by default. When on, the plugin can be deactivated by anyone with normal admin permissions. |

## Editing a client

Most fields can be changed via the row's hover **Edit** action or the **Edit** button on the detail view. Partial updates only touch the fields you change — unrelated fields are preserved.

## Deleting a client

Delete is a hard delete. Contacts, claimed domains, custom services, and quick links are removed alongside. Time logs and tickets that referenced the client become orphaned. Prefer **Archived** status for retired clients you might revisit.
