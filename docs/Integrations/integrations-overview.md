---
title: Integrations Overview
excerpt: >-
  All integrations are optional. Connect any combination to import billing or
  time data automatically.
---
# Integrations Overview

Agency Beta works without any integrations — you can manually create plans, log time, and reply to tickets. Integrations are **additive**: they import data from external systems so you don't have to enter it twice.

Every integration class implements one or both of:

- `fetch_plans()` — pulls plan / subscription data (billing integrations)
- `fetch_time_entries($client_id)` — pulls time entries (time-tracking integrations)

Imported records are deduplicated by `external_source` + `external_id`, so re-running an import is safe.

## Available integrations

### Billing

For importing plans and subscription data:

| Integration | Imports | Setup |
|---|---|---|
| [**Stripe**](/docs/integrations-stripe) | Subscriptions, products, prices | API key |
| [**HubSpot**](/docs/integrations-hubspot) | Deals, line items, products | OAuth |
| [**SuiteDash**](/docs/integrations-suitedash-and-wp-umbrella) | Invoices, recurring billing | API key |
| [**WP Umbrella**](/docs/integrations-suitedash-and-wp-umbrella) | Process logs (custom works are write-only on Umbrella's side) | API key |
| [**Nifty**](/docs/integrations-nifty) | Project + list mapping for task creation (not plans) | OAuth |

### Time tracking

For importing time entries:

| Integration | Imports | Setup |
|---|---|---|
| [**Harvest**](/docs/time-tracking-integrations) | Billable time entries | OAuth |
| [**Toggl**](/docs/time-tracking-integrations) | Time entries by workspace | API token |
| [**Clockify**](/docs/time-tracking-integrations) | Time entries by workspace | API key |

## Where they're configured

- **Settings → Billing Integrations** — Stripe, HubSpot, SuiteDash, WP Umbrella, Nifty
- **Settings → Time Tracking** — Harvest, Toggl, Clockify

Each integration has its own connect button or API key field. The status pill on the row shows whether the connection is healthy.

## Per-client mapping

Most billing integrations include a mapping panel on the client detail view: "this Agency Beta client = this Stripe customer / HubSpot company / Nifty project". Once mapped, imports automatically associate records with the right client.

If the mapping is missing, the import either skips the record or stages it as **Unassigned** so you can attach it later.

## Cron-based imports

Integrations register their own scheduled events:

- `ah_cron_billing_import` — nightly
- `ah_cron_time_import` — every 4 hours by default (configurable)

A failure in one integration does not block the others.

## Disabling an integration

Deleting the API key / disconnecting OAuth is enough to disable an integration. Imported records remain in the hub; only future imports stop. Re-connecting later resumes from where it left off.