---
title: Welcome
excerpt: Two companion WordPress plugins forming an agency ↔ client portal.
---
# Welcome to Agency Hub

Agency Hub is a pair of WordPress plugins that connect your agency to every client site you manage. The agency installs **Agency Hub** on its own WordPress site; each client installs **Agency Client View** on theirs. The two talk to each other over a secure REST API, with the agency as the source of truth for all data.

## What you get

- A central dashboard for all clients, care plans, hours pools, time logs, and support tickets
- A per-client care plan page that appears inside the client's WordPress admin
- Automatic data sync from agency → client on a schedule (hourly, daily, weekly, or on-demand)
- Optional pulls from Stripe, HubSpot, SuiteDash, and WP Umbrella for billing data
- Optional pulls from Harvest, Toggl, and Clockify for time entries
- Two-way ticketing: the client submits from their WP admin, the agency replies from the hub

## How the two plugins talk

```
Agency Hub (your WP site)
  │
  ├─ PUSH  ─►  POST /wp-json/agency-client-view/v1/sync
  │             (care plan + hours + task log)
  │
  └─ RECV  ◄─  POST /wp-json/agency-hub/v1/ticket
                (new tickets and replies from clients)
```

The agency hub is **always the source of truth**. The client plugin keeps a local cache (`acv_plan_data` option) for fast display and never writes back except for ticket and reply submissions.

## Authentication

Every client connection uses a unique API key generated in the hub. The raw key is shown once, after which only its SHA‑256 hash is kept in the agency database. All REST calls between the two plugins must include the `X-Agency-API-Key` header.

## Where to next

1. [Install the Agency Hub plugin](/docs/install-agency-hub) on your agency site.
2. [Install the Agency Client View plugin](/docs/install-client-view) on each client site.
3. [Connect the two](/docs/connecting-agency-to-client) using a generated API key.
4. Then start [adding clients](/docs/managing-clients) and [building care plans](/docs/care-plans).