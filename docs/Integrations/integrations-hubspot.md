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
4. After approval, HubSpot redirects you back to Agency Beta and we finish the connection. Tokens are stored encrypted.
5. The integration row shows your HubSpot portal name once connected.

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

HubSpot access tokens expire after 30 minutes. Agency Beta refreshes them automatically — you don't need to reconnect unless you revoke the app from HubSpot's side.

## Disconnecting

Click **Disconnect** on the HubSpot row. The tokens are deleted; previous imports remain in place.

## Webhooks (optional)

For real-time updates instead of scheduled imports, set up HubSpot webhooks on the `deal.propertyChange` and `contact.creation` events. The webhook URL and signing secret are shown on the HubSpot integration row once connected. We validate every incoming webhook against the secret before accepting it.