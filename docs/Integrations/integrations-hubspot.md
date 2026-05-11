---
title: HubSpot
excerpt: OAuth-connected import of HubSpot deals, line items, and contacts.
---
# HubSpot Integration

Connect HubSpot to import deals as plans, contacts as clients, and to pull contact / company context onto your client detail view.

## Connecting

1. Open **Agency Beta → Settings → Billing Integrations → HubSpot**.
2. Click **Connect HubSpot**.
3. You're redirected to HubSpot's OAuth consent screen. Approve the requested scopes:
   - `crm.objects.contacts.read`
   - `crm.objects.companies.read`
   - `crm.objects.deals.read`
   - `crm.objects.line_items.read`
4. After approval, HubSpot redirects back to:
   ```
   admin.php?page=agency-hub-settings&tab=billing&hubspot_callback=1
   ```
   The hub captures the auth code, exchanges it for tokens, and stores them encrypted.
5. The integration row shows your portal name on success.

## What gets imported

Click **Import** on the HubSpot row to pull:

- **Deals** — every closed-won deal becomes a candidate plan. The deal name maps to the plan name; deal amount is informational.
- **Line items** — each becomes a service line on the plan.
- **Contacts and companies** — used to match deals to existing clients (by email or domain), or to stage new draft clients.

## Mapping a client to a HubSpot company

On the client detail view, the **HubSpot** panel shows the matched company. Once mapped, the hub pulls extra context:

- Company name, domain, owner
- Open deals (titles + amounts)
- Recent contact activity

This context appears in a sidebar so support staff can see the commercial relationship without leaving the hub.

## Token refresh

HubSpot access tokens expire after 30 minutes. The hub uses the refresh token automatically; no manual reconnect is needed unless you revoke the app from HubSpot's side.

## Disconnecting

Click **Disconnect** on the HubSpot row. The tokens are deleted; previous imports remain in place.

## Webhooks (optional)

For real-time updates, register a HubSpot webhook subscription on `deal.propertyChange` and `contact.creation` pointing to:

```
POST https://yourhub.com/wp-json/agency-hub/v1/hubspot-webhook
```

The hub validates the signature using your HubSpot client secret.