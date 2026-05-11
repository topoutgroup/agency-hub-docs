---
title: Security & Audit Logs
excerpt: Roles, capabilities, audit log, and security signals.
---
# Security & Audit Logs

Agency Beta ships with a granular role / capability system and an optional **Security Audit** extension that records every meaningful action in an audit log. Both client-side and hub-side events are captured — the client plugin sends its events back to the hub on each sync, so you have one consolidated log across every site you manage.

## Capabilities

The hub registers four custom capabilities. Map them to roles however your team is structured.

| Capability | Grants access to |
|---|---|
| `ah_access` | Tickets, internal notes, ticket replies |
| `ah_manage_clients` | Clients, plans, reports, announcements |
| `ah_manage_settings` | Settings, integrations, extensions |
| `manage_options` | Standard WP super-admin caps; required for security logs |

Default mappings:

- **Administrator** — all four capabilities
- **Editor / Author** — none by default; assign explicitly

## Audit log

When the **Security Audit** extension is enabled (under **Agency Beta → Extensions**), every state-changing action writes a row to the audit log. Open **Agency Beta → Security Logs** to view it.

Logged events include:

- Client created / updated / deleted
- Plan created / updated / deleted
- API key generated / regenerated
- Ticket created / replied / status changed
- Sync run (success or failure)
- Setting changed (which key, who changed it)
- Integration connected / disconnected

Each row records: timestamp, actor (WP user), event type, target (client / plan / ticket id), and a context blob with old / new values where appropriate.

## Cross-site audit

Client sites running Agency Client View 2.0+ post their own events back to the hub:

- API key paste / connection setup
- Ticket submitted from the client side
- Sync received
- Plugin activated / deactivated

This happens through the same REST endpoint set, also keyed off `X-Agency-API-Key`. The events appear in the same Security Logs view with a **client_site** source label.

## Privacy

The audit log stores actor user IDs, not full user records. Pruning the log periodically is a good practice if you handle data subject deletion requests.

## Live updates and update channel

Under **Settings → Security**:

- **Update channel** — choose `stable`, `beta`, or `off` to control which release stream the plugin auto-updates from.
- **Live updates** — when on, non-breaking releases are pulled and installed automatically. When off, you decide release-by-release.

## Hardening notes

The security baseline today:

- All admin form submissions check `current_user_can('manage_options')` (or the relevant `ah_*` capability) plus `check_admin_referer()` for nonces.
- All AJAX handlers call `check_ajax_referer()`.
- All DB queries use `$wpdb->prepare()`.
- All template output is escaped with `esc_html()` / `esc_attr()` / `esc_url()` / `wp_kses_post()`.

Further hardening (encrypted at-rest API keys, full nonce coverage on every form, rate limiting on REST endpoints) is on the roadmap.