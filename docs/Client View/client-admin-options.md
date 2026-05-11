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

Or one **Hub Key** field if the agency issued a bundled key. Clicking **Connect** runs a status check (`GET /wp-json/agency-client-view/v1/status` on the WordPress side, or `/jsonapi/drupal-client-view/v1/status` on Drupal). On success, the form is replaced with the live Care Plan view.

## Resetting the connection

If the API key has been rotated by the agency or you need to point the client at a different Agency Beta team:

### WordPress

1. Go to `wp-admin/admin.php?page=agency-client-view&action=reset` (admin only).
2. Confirm the reset.
3. The plugin clears `acv_plan_data` and the connection settings; the setup form reappears.

This is also exposed as `POST /wp-json/agency-client-view/v1/reset` for super-admins, in case the page is unreachable.

### Drupal

1. Go to `/admin/care-plan/reset` (administer-permission users only).
2. Confirm the reset.
3. The module clears the cached plan data and connection config; the setup form reappears.

## Dashboard link replacement (WordPress only)

When **Replace Dashboard Link** is enabled in Agency Beta for this client, the standard WordPress **Dashboard** menu item is removed and replaced with a direct link to **Care Plan**. The client lands on the Care Plan page first by default.

This only takes effect after the next sync — the client side reads the flag from the synced payload.

## Hide from plugin / module list

When **Hide From Plugin List** is enabled:

- **WordPress**: the plugin is filtered out of **Plugins → Installed Plugins** for users without the `manage_network` capability.
- **Drupal**: the module is hidden from **Extend** for users without `administer modules` (note: Drupal's hide is best-effort; users with full admin can still see it via Drush).

The plugin still runs; clients just cannot deactivate or uninstall it from the UI.

This is the recommended setup for managed clients to prevent accidental deactivation.

## SSO and provisioning (optional)

The client plugin exposes endpoints for advanced workflows. Paths shown are WordPress; Drupal mirrors these under `/jsonapi/drupal-client-view/v1/...`.

| Endpoint | Purpose |
|---|---|
| `POST /wp-json/agency-client-view/v1/sso` | Agency Beta mints a one-time login token; the client side validates and signs the user in. |
| `POST /wp-json/agency-client-view/v1/provision/admin` | Agency Beta provisions a new admin user on the client site (e.g. for emergency access). |
| `GET /wp-json/agency-client-view/v1/users` | List users on the client site. |
| `GET /wp-json/agency-client-view/v1/users/access` | List users with a specific role. |
| `POST /wp-json/agency-client-view/v1/contacts/sync` | Plugin reports user accounts back to Agency Beta so they appear under the client's **Contacts** tab. |

All endpoints require the `X-Agency-API-Key` header. SSO and provisioning are off by default; the agency has to opt in per client.

## What the client cannot change

- Plan name, hours, services, addons — all pushed from Agency Beta
- Quick links — pushed from Agency Beta
- Branding — pushed from Agency Beta
- Sync schedule — controlled by Agency Beta

This is intentional: Agency Beta is the source of truth.
