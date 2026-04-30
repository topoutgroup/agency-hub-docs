---
title: Troubleshooting & FAQ
---
Common issues and how to resolve them. If a problem isn't covered here, check the **Security Logs** page in the hub for clues, or enable WP_DEBUG_LOG.

## Sync Failures

### Symptom: Manual sync button shows error or 'Failed'

**Check, in order:**

1. **Client URL is correct** on the client card (Clients → click client → connection panel). Must include `https://` and no trailing slash.
2. **Client plugin is active** on the remote site. Visit `{client-url}/wp-json/agency-client-view/v1/status` in a browser — should return JSON, not 404.
3. **API key matches.** If keys drifted, regenerate from the client card and re-paste into the client site (Care Plan → Setup).
4. **No firewall / WAF** is blocking `wp_remote_post` from the hub. Cloudflare, Wordfence, and managed-host firewalls are common culprits — whitelist the hub's outbound IP.
5. **REST API isn't disabled** on the client site. Some hardening plugins disable `/wp-json/` for unauthenticated users; the client API uses a header, not a cookie, so it must remain reachable.

### Symptom: Sync succeeds but client site shows stale data

Client stores the payload in a single option (`acv_plan_data`). If an object cache is in use (Redis, Memcached) and isn't invalidating, flush it: `wp cache flush` on the client site.

### Symptom: Auto-sync stopped running

WP-Cron only fires when the client site receives traffic. On low-traffic sites, set up a real cron hitting `wp-cron.php` every 5 minutes, or run sync from the hub side via system cron calling `wp ah-sync run`.

Verify the schedule: in the hub, Settings → Sync. After saving, `AH_Sync::reschedule()` re-registers the `ah_cron_sync` event.

## Hours Showing Wrong

Hours are **never stored as a counter** — they're recalculated from `ah_time_logs` for the current billing period every time the page loads.

### Symptom: Hours used is too high or too low

1. **Check the billing period.** The plan's `start_date` + `billing_cycle` defines the period. Open the client card and confirm the period dates shown match what you expect.
2. **Check time-log dates.** Time entries dated outside the current period don't count. Edit any misdated entries from the time-logs admin.
3. **Imported entries duplicated.** If you imported from Harvest/Toggl/Clockify and re-imported, dedupe is by `external_source` + `external_id`. Manual entries created before import will not dedupe — delete duplicates by hand.

### Symptom: Allotted hours wrong on client site

The `hours.allotted` value comes from the plan, not the client record. Edit the plan (Plans → edit) and re-sync.

## API Key Issues

### Symptom: 'Missing API key' or 401 on sync

The raw key is stored in the option `ah_api_key_raw_{client_id}` and is shown **once** at generation time. If the option is deleted or the client row's hash drifts:

- Click **Regenerate API Key** on the client card.
- Copy the new key (shown once).
- Paste into the client site's setup screen (Care Plan → Setup).
- Run a manual sync to confirm.

### Symptom: Lost the key, can't reconnect

Regenerate. The hash on the hub is replaced and the old key is invalidated server-side.

## Nifty Issues

### Symptom: 'Reconnect Nifty' banner appears every hour

**Known limitation.** Nifty's `refresh_token` grant returns error 999 — refresh is broken on Nifty's side. Access tokens expire after ~1 hour, and the only fix is manual reconnect via OAuth.

Workaround: bookmark the OAuth start URL and re-auth before sending tickets to Nifty.

### Symptom: Tickets not creating Nifty tasks

1. **Project + List both selected** on the client card. The list (milestone with `is_list=true`) provides the `task_group_id`.
2. **`nifty-mapping` LD flag enabled** for your user. Without it, dropdowns are hidden and no project ID is stored.
3. **Token still valid.** Check Settings → Nifty for the connection state.
4. **Labels exist in Nifty workspace.** Priority labels ('High Priority', 'Medium Priority', 'Low Priority') are matched by name. Create them in Nifty if missing.

### Symptom: 400 Bad Request when creating tasks

`task_group_id` must be a milestone ID, not a project ID. Re-select the list on the client card.

## Ticket Issues

### Symptom: Client form submits but no ticket appears

- Confirm the client URL points to the correct hub (the form posts to `{hub}/wp-json/agency-hub/v1/ticket`).
- Check the hub's **Security Logs** for rejected requests — usually an API key mismatch.
- Inspect browser console / network tab for the response body.

### Symptom: Replies aren't reaching the client

Hub-side replies are pushed on next sync (the payload includes ticket state). Force a manual sync, or wait for auto-sync.

### Symptom: Attachments missing

WordPress upload size limits apply. Check `upload_max_filesize` and `post_max_size` in PHP, plus any host-side limits.

## Common HTTP Errors

| Code | Meaning | Fix |
|---|---|---|
| 401 | Invalid or missing `X-Agency-API-Key` | Regenerate key, re-paste on client |
| 403 | Capability check failed | User needs `manage_options` |
| 404 | Endpoint not found | Client plugin not active, or REST disabled |
| 410 | Resource removed | Plan or client deleted on hub |
| 422 | Validation failed | Check payload — usually missing required field |
| 500 | Server error | Check hub error log; often a DB issue |

## Reset / Disconnect

### Disconnect a client (preserve data on hub)

- On the client site: Care Plan → **Reset Connection**. Wipes `acv_plan_data` and the stored API key.
- On the hub: Clients → edit → **Deactivate**. Hub keeps history; sync stops.

### Fully remove integration

- Deactivate and delete the client plugin on the client site.
- Delete the client row on the hub (irreversible — exports first via Settings → Import/Export).

## Where to Look First

| Problem area | First place to check |
|---|---|
| Sync | Client card → connection panel + Security Logs |
| Hours | Time Logs admin filtered by client + period |
| Tickets | Tickets admin → Security Logs for inbound failures |
| Nifty | Settings → Nifty + browser console (LD flag) |
| API key | `ah_api_key_raw_{id}` option exists? |
| Cron | `wp cron event list` on the hub |

## Still Stuck?

Enable verbose logging:

```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

The hub's Sentry integration captures unhandled exceptions automatically; Nifty failures are tagged with the `nifty` context and include the request payload.