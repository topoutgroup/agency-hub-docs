---
title: Stripe
excerpt: Import Stripe subscriptions as Agency Beta plans.
---
# Stripe Integration

Connecting Stripe lets the hub import your active subscriptions, products, and prices and turn them into draft plans. Useful when each retainer maps to a recurring Stripe subscription.

## Connecting

1. In your Stripe dashboard, create a **restricted API key** with read access to:
   - Customers
   - Subscriptions
   - Products
   - Prices
2. Copy the `rk_live_...` (or `rk_test_...`) key.
3. Open **Agency Beta → Settings → Billing Integrations → Stripe**.
4. Paste the key and click **Connect**.
5. The hub runs a test request and shows your account name on success.

## Importing

Click **Import Plans** on the integration row. The hub:

1. Fetches active subscriptions paginated.
2. For each, looks up the customer and the price.
3. Maps the price's `recurring.interval` to a billing cycle (`month` → monthly, `year` → annual, etc.).
4. Stages a draft plan with the product name and the price's nickname / amount.
5. Stages a draft client (using the Stripe customer email) if no matching client exists in the hub.

Drafts appear under **Plans** and **Clients** with a **Draft** badge. Review and publish each before they go into production.

## Mapping a client to a Stripe customer

On the client detail view, the **Stripe** panel shows the matched customer (or a search box if none). Once mapped:

- Future subscription updates flow to this client automatically.
- The client's plan stays in sync with their Stripe subscription state.

## What syncs back to Stripe

Nothing. The integration is import-only. Cancellations, plan changes, and pricing updates are made in Stripe and pulled into the hub on the nightly import. The hub never writes to Stripe.

## Webhooks (optional)

For near-real-time updates, register a Stripe webhook pointing to:

```
POST https://yourhub.com/wp-json/agency-hub/v1/stripe-webhook
```

Subscribe to `customer.subscription.updated`, `.deleted`, and `invoice.paid`. The hub validates the signature against your webhook secret, set under **Settings → Billing Integrations → Stripe → Webhook secret**.

## Disconnecting

Delete the API key on the Stripe row. All previously-imported plans and customer mappings are preserved; only future imports stop.