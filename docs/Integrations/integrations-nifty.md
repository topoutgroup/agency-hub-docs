---
title: Nifty
excerpt: Push tickets to Nifty.pm as tasks, mapped per-client.
---
# Nifty Integration

Nifty.pm is a project management tool. The Nifty integration lets you push **support tickets from Agency Beta into Nifty as tasks** — useful when project work and support work share the same task board.

The integration is **per-client**: each client maps to one Nifty project plus one list inside that project. Tasks created from a ticket land in that list.

## Connecting

1. In Nifty, create an OAuth app under **Settings → API**.
2. Set the redirect URI to the OAuth callback URL shown in **Settings → Billing Integrations → Nifty** on your workspace.
3. Copy the client ID and client secret.
4. Open **Agency Beta → Settings → Billing Integrations → Nifty**.
5. Paste the client ID and secret, then click **Connect Nifty**.
6. Approve the OAuth scopes on Nifty's consent screen.
7. The integration row shows your Nifty workspace name when the connection is healthy.

## Mapping a client to a Nifty project

On the client detail view:

1. Pick the **Nifty project** from the dropdown.
2. Pick a **List** from the dropdown that loads.
3. Click **Save**.

If the dropdowns don't appear, the Nifty integration may not be enabled for your account — contact support to turn it on.

## Creating a task from a ticket

On any open ticket, click **Push to Nifty**. We:

1. Create a task in the mapped list with the ticket subject as the name.
2. Tag it with the right priority label (see mapping below).
3. Remember the task we created so subsequent pushes update it instead of duplicating.

## Priority → label mapping

Nifty uses workspace-wide **labels** (called **Tags** in their UI) instead of priority. We map:

| Ticket priority | Nifty label name |
|---|---|
| Urgent / High | High Priority |
| Normal | Medium Priority |
| Low | Low Priority |

If a matching label doesn't exist in your Nifty workspace, the task is created without one and a warning shows up in your Security Logs. Create the labels in Nifty to fix it.

## Token expiry caveat

Nifty access tokens expire after roughly 1 hour. Their refresh endpoint is currently broken (returns an error code 999), so we can't refresh access automatically.

**What we do about it:**

- On refresh failure, we try the existing token one more time so an in-flight push still has a chance.
- After that, you'll see a **Reconnect Nifty** banner. Click it to re-run the OAuth flow.

Expect to reconnect roughly hourly until Nifty fixes their refresh endpoint.

## Need API details?

If you're building against the Nifty endpoints directly, see the [REST API reference](/docs/rest-api-reference). All Nifty failures (token refresh, task creation, label sync) show up in your **Security Logs** with a `nifty` tag.
