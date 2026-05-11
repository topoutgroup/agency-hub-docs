---
title: Client-side Admin Options
excerpt: Setup screen, dashboard replacement, hide-from-list, and reset.
---
# Client-side Admin Options

The Client View plugin (WordPress or Drupal flavor) has a thin admin layer on the client side. Most settings are pushed down from Agency Beta during sync; only connection settings are configured locally.

## Setup screen

Until the connection is configured, the **Care Plan** page displays a setup form with two fields:

| Field | What to enter |
|---|---|
| **Agency Beta URL** | Your Agency Beta team URL, including `https://` |
| **API Key** | The key the agency generated for this client |

Or one **Hub Key** field if the agency issued a bundled key. Clicking **Connect** runs a quick status check against Agency Beta. On success, the form is replaced with the live Care Plan view.

## Resetting the connection

If the API key has been rotated by the agency or you need to point the client at a different Agency Beta team:

### WordPress

1. Go to the Care Plan page in WP Admin, then click **Reset Connection** (visible to administrators).
2. Confirm the reset.
3. The plugin clears the cached plan data and connection settings; the setup form reappears.

If the page is unreachable, super-admins can also reset programmatically — see the [REST API reference](/docs/rest-api-reference) for the endpoint.

### Drupal

1. Go to `/admin/care-plan/reset` (administer-permission users only).
2. Confirm the reset.
3. The module clears the cached plan data and connection config; the setup form reappears.

## Dashboard link replacement (WordPress only)

When **Replace Dashboard Link** is enabled in Agency Beta for this client, the standard WordPress **Dashboard** menu item is removed and replaced with a direct link to **Care Plan**. The client lands on the Care Plan page first by default.

This only takes effect after the next sync — the client side reads the flag from the synced payload.

## Hide from plugin / module list

When **Hide From Plugin List** is enabled:

- **WordPress**: the plugin is hidden from **Plugins → Installed Plugins** for non-super-admin users.
- **Drupal**: the module is hidden from **Extend** for non-admin users (best-effort; full admins can still see it via the command line).

The plugin still runs; clients just cannot deactivate or uninstall it from the UI.

This is the recommended setup for managed clients to prevent accidental deactivation.

## SSO and provisioning (optional)

The client plugin supports a few advanced workflows that the agency can opt into per client:

| Feature | What it does |
|---|---|
| **SSO** | An agency staffer can log into the client site with one click — no shared password required. |
| **Admin provisioning** | The agency can create a new admin user on the client site for emergency access. |
| **User listing** | Agency Beta can pull the list of users on the client site, including which role each one has. |
| **Contact sync** | The plugin reports user accounts back to Agency Beta so they appear under the client's **Contacts** tab. |

SSO and provisioning are off by default. If you're building against the underlying endpoints, see the [REST API reference](/docs/rest-api-reference).

## What the client cannot change

- Plan name, hours, services, addons — all pushed from Agency Beta
- Quick links — pushed from Agency Beta
- Branding — pushed from Agency Beta
- Sync schedule — controlled by Agency Beta

This is intentional: Agency Beta is the source of truth.
