---
title: Care Plans
excerpt: Define reusable plans with services, addons, hours, and billing cycles.
---
# Care Plans

A **care plan** is a reusable template that bundles together services, addons, an hours allotment, and a billing cycle. Attach a plan to a client and the hub starts tracking hours and pushing services to the client's care plan page.

## Where plans live

Plans are managed under **Agency Beta → Plans**. Each plan stores:

- **Name** — e.g. "Standard Care", "Premium Care"
- **Allotted hours per period**
- **Billing cycle** — monthly, quarterly, semi-annual, annual
- **Minimum term** — informational, displayed to the client
- **Services** (child rows in `ah_plan_services`) — a list of inclusions, e.g. "Weekly Software Updates"
- **Available addons** (child rows in `ah_plan_addons`) — add-ons the client can choose, e.g. "Website Hosting"

## Creating a plan

1. Open **Agency Beta → Plans → Add New**.
2. Fill in name, allotted hours, billing cycle, minimum term.
3. Add services one per row. Each becomes a checkmark line on the client's care plan page.
4. Add addons one per row. These display in the **Available Addons** section so clients know what they can upgrade to.
5. Click **Save Plan**.

## Attaching a plan to a client

1. Open the client detail view.
2. In the **Plan** panel, choose a plan from the dropdown and set:
   - **Plan start date** — used as the anchor for billing periods (see below)
   - **Plan end date** (optional) — for fixed-term retainers
3. Click **Save**.
4. Run **Sync Now** to push the plan to the client side.

## Billing periods and how hours roll over

The hub never stores a hours-remaining counter. Instead, it sums the `minutes` column from `ah_time_logs` for the current billing period and divides by 60.

The current billing period is calculated by walking forward from `plan_start_date` in increments of the billing cycle until "today" falls inside one. For example:

- Plan starts **2026-01-15**, monthly cycle
- On **2026-04-29** the current period is **2026-04-15 → 2026-05-15**
- Only time logs whose `log_date` falls in that range count toward used hours

This means hours **do not roll over** between periods. They reset every cycle.

## Overriding services or addons per client

Most agencies use the plan template as-is. If a single client needs an extra service or a different addon, you can override the lists on the client detail view. The override replaces the plan's defaults for that client only and is what gets pushed in the sync payload.

## Importing plans from billing systems

If you've connected Stripe, HubSpot, SuiteDash, or WP Umbrella under **Settings → Billing Integrations**, plans can be imported as drafts. See [Integrations Overview](/docs/integrations-overview) for the per-integration setup.

## What gets sent to the client

A care plan in the sync payload looks like:

```json
{
  "plan": {
    "name": "Standard Care",
    "billing_cycle": "monthly",
    "start_date": "2026-01-15",
    "end_date": null,
    "minimum_term": "12 months"
  },
  "services": ["Weekly Software Updates", "Daily Backups"],
  "addons_available": ["Website Hosting", "Premium Support"],
  "hours": { "allotted": 5, "used": 2.5, "remaining": 2.5 }
}
```