---
title: Client-side Admin Options
excerpt: Setup screen, dashboard replacement, hide-from-list, and reset.
---
# Client-side Admin Options

The client side has a thin admin layer. Most settings are pushed down from the agency hub during sync; only connection settings are configured locally.

## Setup screen

Until the connection is configured, **Care Plan** displays a setup form with two fields:

| Field | What to enter |
|---|---|
| **Agency Hub URL** | Full URL of the agency's WordPress site, including `https://` |
| **API Key** | The key the agency generated for this client |

Clicking **Connect** runs a status check (`GET /wp-json/agency-hub/v1/status` on the hub side, hitting back to the client's `/v1/status` to verify the round trip). On success, the form is replaced with the live Care Plan view.

## Resetting the connection

If the API key has been rotated by the agency or you need to point the client at a different hub:

1. Go to the URL `wp-admin/admin.php?page=agency-client-view&action=reset` (admin only).
2. Confirm the reset.
3. The plugin clears `acv_plan_data` and the connection settings; the setup form re-appears.

This is also exposed as `POST /wp-json/agency-client-view/v1/reset` for super-admins, in case the page is unreachable.

## Dashboard link replacement

When **Replace Dashboard Link** is enabled in the hub for this client, the standard WordPress **Dashboard** menu item is removed (`remove_menu_page`) and replaced with a direct link to **Care Plan**. The client's WP admin lands them on the Care Plan page first by default.

This only takes effect after the next sync — the client side reads the flag from the synced payload.

## Hide from plugin list

When **Hide From Plugin List** is enabled, the plugin is filtered out of **Plugins → Installed Plugins** for users without the `manage_network` capability. The plugin still runs; clients just cannot deactivate or delete it from the WP UI.

This is the recommended setup for managed clients to prevent accidental deactivation.

## SSO and provisioning (optional)

The client plugin exposes two REST endpoints for advanced workflows:

- `POST /wp-json/agency-client-view/v1/sso` — the hub mints a one-time login token for a specific WP user, the client side validates and signs them in.
- `POST /wp-json/agency-client-view/v1/provision/admin` — the hub provisions a new admin user on the client site (e.g. for emergency access).
- `GET /wp-json/agency-client-view/v1/users` — list users on the client site.
- `GET /wp-json/agency-client-view/v1/users/access` — list users with a specific role.

All endpoints require the `X-Agency-API-Key` header. SSO and provisioning are off by default; the hub has to opt in per client.

## What the client cannot change

- Plan name, hours, services, addons — all pushed from the hub
- Quick links — pushed from the hub
- Branding — pushed from the hub
- Sync schedule — controlled by the hub

This is intentional: the agency is the source of truth.