---
title: Troubleshooting & FAQ
---
Common issues and how to resolve them. If a problem isn't covered here, check **Security Logs** in your workspace for clues, or [contact support](mailto:hello@agency-beta.com).

## Sync Failures

### Symptom: Manual sync button shows error or 'Failed'

**Check, in order:**

1. **Client URL is correct** on the client card. Must include `https://` and no trailing slash.
2. **Client plugin is active** on the remote site. Visit the connection status URL we show on the client card — it should return a small JSON response, not a "not found" page.
3. **API key matches.** If keys drifted, regenerate from the client card and re-paste into the client site's setup screen.
4. **No firewall / WAF** is blocking traffic from Agency Beta. Cloudflare, Wordfence, and managed-host firewalls are common culprits — allow our outbound IPs in their settings.
5. **REST API isn't disabled** on the client site. Some hardening plugins disable the WordPress REST API entirely; the client plugin needs it on to receive syncs.

### Symptom: Sync succeeds but client site shows stale data

The client plugin caches the latest payload. If an object cache (Redis, Memcached) on the client site isn't invalidating, flush it from the client's hosting control panel.

### Symptom: Auto-sync stopped running

WordPress's scheduler only fires when the client site receives traffic. On low-traffic sites, ask the host to set up a real cron job hitting `wp-cron.php` every 5 minutes.

Verify the schedule in your Agency Beta workspace under **Settings → Sync**. Saving the page re-registers the background job.

## Hours Showing Wrong

Hours are **never stored as a counter** — they're recalculated from your time entries every time the page loads.

### Symptom: Hours used is too high or too low

1. **Check the billing period.** The plan's start date + cycle defines the period. Open the client card and confirm the period dates match what you expect.
2. **Check time-entry dates.** Entries dated outside the current period don't count. Edit any misdated entries.
3. **Imported entries duplicated.** Imports from Harvest / Toggl / Clockify are deduplicated against each other, but a manual entry created *before* an import won't dedupe. Delete duplicates by hand.

### Symptom: Allotted hours wrong on client site

The allotment comes from the plan, not the client record. Edit the plan and run **Sync Now** for that client.

## API Key Issues

### Symptom: 'Missing API key' or authentication error on sync

The raw API key is shown **once** at the moment you generate it. If you don't have a record of it or the key on the client site no longer matches:

- Click **Regenerate API Key** on the client card.
- Copy the new key (shown once).
- Paste into the client site's setup screen (Care Plan → Setup).
- Run a manual sync to confirm.

### Symptom: Lost the key, can't reconnect

Regenerate. The old key is invalidated on the hub side as soon as a new one is created, so a regenerate-and-repaste always works.

## Nifty Issues

### Symptom: 'Reconnect Nifty' banner appears every hour

**Known limitation.** Nifty's token refresh endpoint returns error 999, so we can't refresh access automatically. Access tokens last ~1 hour and the only fix is to manually reconnect via OAuth.

Workaround: bookmark the connect link and re-auth before sending tickets to Nifty.

### Symptom: Tickets not creating Nifty tasks

1. **Project and list are both selected** on the client card.
2. **Nifty integration is enabled** for your account.
3. **Token still valid.** Check **Settings → Nifty** for the connection state.
4. **Labels exist in your Nifty workspace.** Priority labels ('High Priority', 'Medium Priority', 'Low Priority') are matched by name — create them in Nifty if they're missing.

### Symptom: Task creation fails with a bad-request error

Re-select the list on the client card and try again. Nifty needs a specific list ID (not just a project), and the picker stores the right one when you re-select.

## Ticket Issues

### Symptom: Client form submits but no ticket appears

- Confirm the client URL points to your Agency Beta workspace.
- Check **Security Logs** for rejected inbound requests — usually an API key mismatch.
- Inspect the browser console / network tab on the client site for the response body.

### Symptom: Replies aren't reaching the client

Hub-side replies are pushed on next sync. Force a manual sync from the client card, or wait for the next scheduled run.

### Symptom: Attachments missing

WordPress upload size limits apply on the client side. Ask your hosting provider to raise upload-size limits if attachments aren't going through.

## Common errors

| Code | Meaning | Fix |
|---|---|---|
| 401 | Invalid or missing API key | Regenerate key, re-paste on client |
| 403 | Permission denied | The user needs an admin role on the client site |
| 404 | Endpoint not found | Client plugin not active, or REST API disabled |
| 410 | Resource removed | Plan or client deleted on hub |
| 422 | Validation failed | Check payload — usually a missing required field |
| 500 | Server error | Contact support |

## Reset / Disconnect

### Disconnect a client (preserve data on the hub)

- On the client site: Care Plan → **Reset Connection**. Wipes the cached payload and stored API key.
- On the hub: open the client → **Deactivate**. The hub keeps history; sync stops.

### Fully remove the integration

- Deactivate and delete the companion plugin on the client site.
- Delete the client on the hub (irreversible — export first via **Settings → Import/Export**).

## Where to Look First

| Problem area | First place to check |
|---|---|
| Sync | Client card → connection panel + Security Logs |
| Hours | Time Logs admin filtered by client + period |
| Tickets | Tickets admin → Security Logs for inbound failures |
| Nifty | Settings → Nifty + browser console |
| API key | Client card → API key panel |
| Schedule | Settings → Sync |

## Still Stuck?

Email [hello@agency-beta.com](mailto:hello@agency-beta.com) with:

- Your workspace URL
- The client name or ID involved
- A screenshot of the error and the time it happened (so we can find it in the audit log)

If a support engineer needs to sign into your workspace to investigate, you'll see a record of every action they take in **Security Logs** — see the [support access policy](/docs/support-access).
