---
title: Nifty
excerpt: Push tickets to Nifty.pm as tasks, mapped per-client.
---
# Nifty Integration

Nifty.pm is a project management tool. The Nifty integration lets you push **support tickets from Agency Beta into Nifty as tasks** — useful when project work and support work share the same task board.

The integration is **per-client**: each client maps to one Nifty project + one list within that project. Tasks created from a ticket land in that list.

> The Nifty mapping UI is gated behind the `nifty-mapping` LaunchDarkly flag. If you don't see the project / list dropdowns on the client card, ensure the flag is enabled for your environment.

## Connecting

1. In Nifty, create an OAuth app under **Settings → API**.
2. Set the redirect URI to:
   ```
   https://yourhub.com/wp-json/agency-hub/v1/nifty-callback
   ```
3. Copy the client ID and client secret.
4. Open **Agency Beta → Settings → Billing Integrations → Nifty**.
5. Paste the client ID and secret, then click **Connect Nifty**.
6. Approve the OAuth scopes on Nifty's consent screen.
7. The integration row shows your workspace name on success.

## Mapping a client to a Nifty project

On the client detail view (with the `nifty-mapping` flag on):

1. Pick the **Nifty project** from the dropdown. Stored in option `ah_client_nifty_{client_id}`.
2. Pick a **List** from the dropdown that loads. The list ID is stored in option `ah_client_nifty_task_group_{client_id}` and is passed as `task_group_id` when creating tasks.
3. Click **Save**.

## Creating a task from a ticket

On any open ticket, click **Push to Nifty**. The hub:

1. Builds a `POST /tasks` payload with:
   - `name` — the ticket subject
   - `task_group_id` — the list mapped to this client
   - `labels` — a single label derived from the ticket priority (see below)
2. Sends the payload with the bearer access token.
3. Stores the returned task ID against the ticket so subsequent pushes update rather than duplicate.

## Priority → label mapping

Nifty uses workspace-wide **labels** (called **Tags** in their UI) instead of priority. The hub maps:

| Hub priority | Nifty label name |
|---|---|
| `urgent` / `high` | High Priority |
| `normal` | Medium Priority |
| `low` | Low Priority |

Labels are fetched via `GET /labels?type=0&limit=100&offset=0` and cached for 1 hour as `ah_nifty_label_map` (transient). If a label name doesn't exist in your workspace, the task is created without a label and a warning is logged.

## Token expiry caveat

Nifty access tokens expire after roughly 1 hour. The hub attempts to refresh using `grant_type=refresh_token`, but Nifty's refresh endpoint **consistently returns error code 999**, which is broken on Nifty's side.

**Workarounds the hub applies:**

- On refresh failure, the expired access token is used as a fallback for one more attempt (so a task creation in flight when the token expires still has a chance of succeeding).
- Beyond that, you must re-authorize manually under **Settings → Billing Integrations → Nifty → Reconnect**, which re-runs the OAuth flow.

For active integrations, expect to reconnect roughly hourly until Nifty fixes their refresh-token endpoint.

## Endpoints used

| Method | Path | Notes |
|---|---|---|
| `GET` | `/projects` | Lists Nifty projects (response key: `projects`) |
| `GET` | `/milestones?project_id=X&is_list=true` | Lists — milestones with `is_list=true` are what Nifty UI calls "Lists" |
| `GET` | `/labels?type=0&limit=100&offset=0` | Workspace-wide task labels (`type=0` for task labels) |
| `POST` | `/tasks` | Create a task (`name`, `task_group_id`, optional `labels` array, optional `priority` 1-4) |

Known bad endpoints: `/task_groups` (with underscore) does not exist; `/taskgroups?project_id=X` and `/taskgroups?milestone_id=X` both return HTTP 400.

## Observability

All Nifty failures (token refresh errors, task creation errors, label fetch errors) are captured to Sentry via `AH_Nifty::capture()` with a `nifty` context block. LaunchDarkly evaluations of the `nifty-mapping` flag are attached to those events automatically.