---
title: Reports & Announcements
excerpt: Cross-client reports and broadcast announcements.
---
# Reports & Announcements

## Reports

**Agency Beta → Reports** is a cross-client view that surfaces utilisation patterns and ticket trends. Use it for retainer reviews and capacity planning.

### Available reports

- **Hours utilisation** — used vs allotted per client for the current and previous billing periods
- **Tickets by status** — open / in-progress / waiting / resolved / closed counts
- **Tickets opened over time** — stacked bar by month
- **Time logs by source** — manual vs Harvest vs Toggl vs Clockify vs WP Umbrella

### Filters

Reports support a **month / year filter** so you can pull a specific period without rebuilding the data set. The default is the current month.

### Nonprofit donations summary

If any clients are flagged as nonprofits with an active discount, a **Nonprofit Donations** card appears at the top of the Reports page. It rolls up across all qualifying clients:

- **Donating** — total monthly-equivalent and annualized donation, plus the count of nonprofit clients
- **Nonprofits paying** — total monthly-equivalent and annualized amount the nonprofits are still paying

Totals are computed live from each client's plan price, discount, and billing cycle — see [Nonprofit clients](/docs/managing-clients#nonprofit-clients) for how the per-client numbers are derived.

### Per-client report

Every client also has a single-client report available via the API. This is the same data the Reports page renders, scoped to one client — useful for embedding into your own internal dashboards. See the [REST API reference](/docs/rest-api-reference) for the endpoint.

## Announcements

Announcements are messages broadcast to **every connected client site** at once. They appear at the top of the Care Plan page until the client dismisses them, or they expire.

### Creating an announcement

1. Open **Agency Beta → Announcements**.
2. Click **Add Announcement**.
3. Fill in:
   - **Title**
   - **Body** (markdown / HTML)
   - **Severity** — info, warning, critical
   - **Start date** / **End date**
   - **Audience** — all clients or a status filter (active, paused, etc.)
4. Click **Publish**.

The announcement is included in the next sync payload to every client whose status matches the audience filter.

### Common uses

- Maintenance windows: "We will be performing routine updates this Sunday."
- Service notices: "Hosting renewal due dates are now visible inline."
- Outage / incident comms: "We're investigating a slow-loading dashboard issue."

### Lifecycle

- **Pending** — created but not yet within the start window
- **Active** — currently displayed on client sites
- **Expired** — past the end date; automatically hidden

Deleting a published announcement removes it from the next sync; it stays visible on client sites until they sync.