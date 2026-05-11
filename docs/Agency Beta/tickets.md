---
title: Tickets
excerpt: Receive, reply to, and resolve support tickets submitted from client sites.
---
# Tickets

Clients open tickets from the **Care Plan** page on their own WordPress admin. Each submission is posted to your hub at `POST /wp-json/agency-hub/v1/ticket` with the client's API key in the `X-Agency-API-Key` header. The hub stores the ticket in `ah_tickets`, attachments in `ah_ticket_attachments`, and replies in `ah_ticket_replies`.

## Where to find them

- **Agency Beta → Tickets** — cross-client inbox of all tickets
- **Client detail view → Tickets** — single-client thread

The inbox supports a status filter and a month/year filter so you can scope to anything from "all open this week" to "everything from last quarter".

## Ticket statuses

| Status | Meaning |
|---|---|
| **Open** | New from the client; awaiting first response |
| **In Progress** | You've replied at least once |
| **Waiting on client** | You've asked for more info |
| **Resolved** | Marked done from the agency side |
| **Closed** | Archived; no further activity expected |

Status changes are reflected back to the client on the next sync.

## Replying to a ticket

1. Open a ticket from **Tickets** or from the client detail view.
2. The thread shows every message, oldest at top.
3. Type your reply in the editor. Click **Add files** to attach images or PDFs.
4. Choose a status (the status the ticket should move to after you submit) and click **Send**.

The reply is stored in `ah_ticket_replies` and posted to the client site so it appears in their ticket form's history.

## Internal notes

Replies have a checkbox: **Internal note**. Internal notes:

- Are visible to anyone with `ah_access` capability on the hub
- Are **not** synced to the client side
- Show up with a yellow ribbon in the thread so they're hard to miss

Internal notes are the right place for billing comments, escalation context, or chatter between team members. The note submission permission lives behind `ah_access` (see [Security & Audit Logs](/docs/security-and-audit-logs)).

## Attachments

Clients can attach files to the original submission and to any reply. Attachments are uploaded with the REST request and stored in `ah_ticket_attachments`. They show up inline in the thread — image previews for image MIME types, file links for everything else.

## Ticket form on the client side

The client's care plan page exposes a **Submit a Ticket** form with:

- Subject
- Message body
- Optional file uploads
- Submitter name + email (defaults to the WP user)

There's also a list of **Open tickets** with a scroll bar so a client with a long history can still see them all.

## Inbox tips

- The thread auto-scrolls and pin-to-bottom keeps the latest message in view as you reply.
- The internal-note checkbox state persists per ticket so you don't accidentally publish notes when toggling between tickets.
- Bulk-changing status is not supported; close them one by one to keep the audit log accurate.

## REST endpoints (hub side)

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/wp-json/agency-hub/v1/ticket` | Client opens a new ticket |
| POST | `/wp-json/agency-hub/v1/ticket/{id}/reply` | Client posts a reply |

Both require the `X-Agency-API-Key` header.