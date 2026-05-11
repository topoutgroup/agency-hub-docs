---
title: Security & Audit Logs
excerpt: Roles, permissions, audit log, and security signals.
---
# Security & Audit Logs

Agency Beta has a roles-and-permissions system on every team plus a built-in **Security Logs** view that records every meaningful action. Events from your workspace and from each client site you manage land in the same log, so you have one consolidated history across every site you support.

## Roles

Each team owns the members it invites. We ship with these roles out of the box:

| Role | Permissions |
|---|---|
| **Owner** | Full control over the team — billing, members, all data |
| **Account Manager** | Manage clients, tickets, time logs, and announcements |
| **Support Staff** | Manage tickets and time logs |

You can adjust which role each teammate has from **Settings → Team** at any time.

## Audit log

Open **Security Logs** in the sidebar to see every action your team has taken. Logged events include:

- Client created / updated / deleted
- Plan created / updated / deleted
- API key generated / regenerated
- Ticket created / replied / status changed
- Sync run (success or failure)
- Setting changed
- Integration connected / disconnected

Each row records the timestamp, who took the action, what was affected (client, plan, ticket, etc.), and a snapshot of the change.

## Cross-site audit

Client sites running the current Agency Client View (WordPress) or Drupal Client View modules post their own events back to your workspace:

- API key paste / connection setup
- Ticket submitted from the client side
- Sync received
- Plugin activated / deactivated

These appear in the same Security Logs view with a **client_site** source label so you can tell agency-side events apart from client-side ones.

## Privacy

The audit log stores user IDs, not full user records. If you delete a teammate, their events stay in the log linked by ID, with the name shown as "Deleted user." Pruning the log periodically is a good idea if you handle data-subject deletion requests for your clients.

## Update channel

Under **Settings → Security** on the WordPress client plugin you can choose how releases roll out:

- **Update channel** — `stable`, `beta`, or `off`
- **Live updates** — when on, non-breaking releases are pulled and installed automatically; when off, you decide release-by-release

These settings affect the companion plugin on each client site, not Agency Beta itself — the hosted app updates on our schedule.

## How we keep this secure

- Every workspace is fully isolated from every other workspace
- API keys are stored hashed; the raw key is only shown once at creation time
- All form submissions are CSRF-protected
- All database queries use parameterized statements
- All output is escaped to prevent XSS
- Support engineers can only sign into your workspace with a ticket reference, a written reason, and a permanent audit row visible to you — see the [support access policy](/docs/support-access)
