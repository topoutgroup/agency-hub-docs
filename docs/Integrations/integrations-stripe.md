---
title: Stripe
excerpt: Import Stripe subscriptions as Agency Beta plans.
---
# Stripe Integration

Connecting Stripe lets Agency Beta import your active subscriptions, products, and prices and turn them into draft plans. Useful when each retainer maps to a recurring Stripe subscription.

## Connecting

1. In your Stripe dashboard, create a **restricted API key** with read access to:
   - Customers
   - Subscriptions
   - Products
   - Prices
2. Copy the restricted key (starts with `rk_live_...` or `rk_test_...`).
3. Open **Agency Beta → Settings → Billing Integrations → Stripe**.
4. Paste the key and click **Connect**.
5. We run a test request and show your Stripe account name once it succeeds.

## Importing

Click **Import Plans** on the integration row. Agency Beta:

1. Fetches your active Stripe subscriptions.
2. For each, looks up the customer and the price.
3. Maps the price's interval to a billing cycle (monthly, annual, etc.).
4. Stages a draft plan with the product name and the price's nickname or amount.
5. Stages a draft client (using the Stripe customer email) if no matching client already exists.

Drafts appear under **Plans** and **Clients** with a **Draft** badge. Review and publish each before they go into production.

## Mapping a client to a Stripe customer

On the client detail view, the **Stripe** panel shows the matched customer (or a search box if none). Once mapped:

- Future subscription updates flow to this client automatically.
- The client's plan stays in sync with their Stripe subscription state.

## What syncs back to Stripe

Nothing. The integration is import-only. Cancellations, plan changes, and pricing updates are made in Stripe and pulled into Agency Beta on the nightly import. We never write to your Stripe account.

## Webhooks (optional)

For near-real-time updates instead of waiting for the nightly import, set up Stripe webhooks. The webhook URL and signing secret are shown on the Stripe integration row. Subscribe to subscription updates, cancellations, and paid invoices. We validate every incoming webhook against the signing secret before accepting it.

## Disconnecting

Delete the API key on the Stripe row. All previously-imported plans and customer mappings are preserved; only future imports stop.