---
title: REST API Reference
excerpt: All REST endpoints — Agency Beta SaaS and the Client View plugins.
---
# REST API Reference

Three sides expose REST endpoints:

| Side | Base URL | Notes |
|---|---|---|
| **Agency Beta (SaaS)** | `https://<your-team>.agencyhub.app/api/agency-hub/v1` | Receives data from client sites |
| **Agency Client View (WordPress)** | `https://<client>/wp-json/agency-client-view/v1` | Receives sync from Agency Beta |
| **Drupal Client View (Drupal)** | `https://<client>/jsonapi/drupal-client-view/v1` | Same protocol, Drupal-side |

Every cross-side route requires the `X-Agency-API-Key` header. Stripe / HubSpot webhooks into Agency Beta use webhook-signature auth instead.

## Authentication

```
X-Agency-API-Key: <raw key>
```

On Agency Beta: the header is hashed with SHA-256 and compared against `clients.api_key_hash` for the matching team and client. On the client side: the header is compared against the API key stored in the local connection settings.

A missing or incorrect key returns `401 Unauthorized`.

## Agency Beta endpoints

Base: `/api/agency-hub/v1`

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `GET` | `/status` | API key | Health check; used by the client-side connect flow |
| `GET` | `/tickets` | API key | List tickets for the calling client |
| `POST` | `/ticket` | API key | Open a new support ticket |
| `POST` | `/ticket/{ticket}/reply` | API key | Reply to an existing ticket |
| `POST` | `/ticket/{ticket}/attachment` | API key | Attach a file to a ticket |
| `POST` | `/security-audit` | API key | Client side posts an audit event for Agency Beta to log |
| `POST` | `/contacts/sync` | API key | Client side reports its user accounts so they appear under the client's **Contacts** tab |

### `GET /status`

Response `200`:

```json
{ "ok": true, "client": "Acme Co.", "client_id": "01HX..." }
```

### `POST /ticket`

Body:

```json
{
  "subject": "Homepage is down",
  "body": "Looks like a 500 error",
  "submitter_name": "Jane Doe",
  "submitter_email": "jane@client.com",
  "attachments": []
}
```

Response `201`:

```json
{ "ticket_id": "01HX...", "status": "open" }
```

### `POST /ticket/{ticket}/reply`

Body:

```json
{
  "body": "Thanks, can you share a screenshot?",
  "attachments": []
}
```

### `POST /security-audit`

Body:

```json
{
  "event": "core_update_failed",
  "summary": "WP core 6.7 update aborted",
  "data": { "wp_version": "6.6", "target_version": "6.7" }
}
```

### `POST /contacts/sync`

Reports user accounts on the client site back to Agency Beta. New emails become `client_contacts` rows; existing rows are updated only where fields are blank — never clobbered.

Body:

```json
{
  "source": "wp_plugin",
  "contacts": [
    {
      "email": "owner@acme.com",
      "name": "Sam Owner",
      "role": "Administrator",
      "external_id": "42"
    },
    {
      "email": "editor@acme.com",
      "name": "Pat Editor",
      "role": "Editor",
      "external_id": "55"
    }
  ]
}
```

`source` must be `wp_plugin` or `drupal_plugin`. Each contact's `last_seen_at` is bumped on every sync.

Response `200`:

```json
{ "ok": true, "created": 1, "updated": 1, "skipped": 0 }
```

## Agency Client View endpoints (WordPress)

Base: `/wp-json/agency-client-view/v1`

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/sync` | API key | Agency Beta pushes a payload |
| `GET` | `/status` | API key | Health check |
| `POST` | `/reset` | super-admin | Clears connection settings |
| `GET` | `/users` | API key | List users on the client site |
| `GET` | `/users/access` | API key | List users with a given role |
| `POST` | `/sso` | API key | Mint a one-time login token |
| `POST` | `/provision/admin` | API key | Provision (or deprovision) an admin user |

### `POST /agency-client-view/v1/sync`

Body is the canonical sync payload. See [Sync](/docs/sync) for the full structure.

Response `200`:

```json
{ "received": true, "synced_at": "2026-05-08T10:00:00+00:00" }
```

### `GET /agency-client-view/v1/status`

Response `200`:

```json
{ "connected": true, "plugin_version": "2.x", "last_sync": "2026-05-08T03:00:00+00:00" }
```

### `POST /agency-client-view/v1/sso`

Body:

```json
{ "user_login": "jane" }
```

Response `200`:

```json
{ "login_url": "https://client.com/wp-login.php?acv_sso=..." }
```

The URL is single-use and expires after 5 minutes.

### `POST /agency-client-view/v1/provision/admin`

Body:

```json
{
  "email": "emergency@youragency.com",
  "display_name": "Agency Support",
  "deprovision": 0
}
```

`deprovision: 1` removes the previously provisioned admin user.

## Drupal Client View endpoints

Base: `/jsonapi/drupal-client-view/v1`

The Drupal module is a thin port of the WordPress plugin — same paths, same payloads, same auth header. Where the WordPress plugin says `/sync`, the Drupal module says `/sync`. The setup screen lives at `/admin/care-plan` instead of `wp-admin`.

## Error format

### Agency Beta (Laravel)

```json
{ "message": "Invalid API key.", "errors": {} }
```

with HTTP status `401`, `404`, or `422` depending on cause.

### Client View (WordPress)

```json
{ "code": "rest_invalid_key", "message": "Invalid API key.", "data": { "status": 401 } }
```

### Client View (Drupal)

Standard JSON:API error envelope with HTTP status code.
