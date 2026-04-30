---
title: REST API Reference
excerpt: All REST endpoints exposed by both plugins.
---
# REST API Reference

Both plugins expose REST routes under WordPress's standard `/wp-json/...` URL space. Every cross-plugin route requires the `X-Agency-API-Key` header. The hub's audit-log + Stripe / HubSpot webhooks use other auth schemes (super-admin or webhook signatures).

## Authentication

```
X-Agency-API-Key: ahk_<raw key>
```

On the hub: the header is hashed with SHA-256 and compared against `api_key_hash` on the matching `ah_clients` row. On the client side: the header is compared against the API key stored in the connection settings.

A missing or incorrect key returns `401 Unauthorized`.

## Agency Hub endpoints

Namespace: `agency-hub/v1`

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/ticket` | API key | Client opens a new support ticket |
| `POST` | `/ticket/{id}/reply` | API key | Client replies to an existing ticket |
| `GET` | `/status` | API key | Health check; used by client-side connect flow |
| `GET` | `/reports/{client_id}` | API key | Per-client report data |
| `POST` | `/security-audit` | API key | Client side posts an audit event for the hub to log |
| `GET` / `POST` | `/nifty-callback` | OAuth state | Nifty OAuth redirect target |

### `POST /agency-hub/v1/ticket`

Body:

```json
{
  "subject": "My homepage is down",
  "body": "Looks like a 500 error",
  "submitter_name": "Jane Doe",
  "submitter_email": "jane@client.com",
  "attachments": [...]
}
```

Response `201`:

```json
{ "ticket_id": 1042, "status": "open" }
```

### `POST /agency-hub/v1/ticket/{id}/reply`

Body:

```json
{
  "body": "Thanks, can you also share a screenshot?",
  "attachments": [...]
}
```

### `GET /agency-hub/v1/status`

Response `200`:

```json
{ "hub": "ok", "client_id": 42, "agency_name": "TopOut Group" }
```

### `GET /agency-hub/v1/reports/{client_id}`

Returns the same payload the **Reports** page renders, scoped to one client.

## Agency Client View endpoints

Namespace: `agency-client-view/v1`

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/sync` | API key | Hub pushes a payload to the client |
| `GET` | `/status` | API key | Health check |
| `POST` | `/reset` | super-admin | Clears connection settings |
| `GET` | `/users` | API key | Lists users on the client site |
| `GET` | `/users/access` | API key | Lists users with a given role |
| `POST` | `/sso` | API key | Mints a one-time login token |
| `POST` | `/provision/admin` | API key | Provisions a new admin user |

### `POST /agency-client-view/v1/sync`

Body is the canonical sync payload. See [Sync](/docs/sync) for the full structure.

Response `200`:

```json
{ "received": true, "synced_at": "2026-04-29T10:00:00+00:00" }
```

### `GET /agency-client-view/v1/status`

Response `200`:

```json
{ "connected": true, "plugin_version": "2.0.0", "last_sync": "2026-04-29T03:00:00+00:00" }
```

### `POST /agency-client-view/v1/sso`

Body:

```json
{ "user_login": "jane" }
```

Response `200`:

```json
{ "login_url": "https://client.com/wp-login.php?ah_sso=..." }
```

The URL is single-use and expires after 5 minutes.

### `POST /agency-client-view/v1/provision/admin`

Body:

```json
{ "email": "emergency@youragency.com", "display_name": "Agency Support" }
```

Provisioning is off by default. The hub has to opt in per client.

## Error format

All endpoints return WordPress's standard `WP_REST_Response` error envelope:

```json
{ "code": "rest_invalid_key", "message": "Invalid API key.", "data": { "status": 401 } }
```