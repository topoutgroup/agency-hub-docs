---
title: The Care Plan Page
excerpt: What your clients see when they open Care Plan in their WP admin.
---
# The Care Plan Page

Once Agency Client View is connected, the **Care Plan** menu item shows your client a polished, branded view of their retainer status. It's a single page that updates automatically every time the agency hub pushes a sync.

## Sections, top to bottom

### 1. Header

- **Agency name** — set in the hub's **Settings → General**
- **Agency logo** — set in **Settings → Branding**
- **Plan name + status pill** — e.g. "Standard Care • Active"

### 2. Hours pool

A progress bar showing **used / allotted** for the current billing period, with a clear remaining number. Updates every sync.

### 3. Plan details

- **Billing cycle** — monthly / quarterly / etc.
- **Plan start date** and **end date**
- **Minimum term** (if set on the plan)

### 4. Services included

A bulleted list pulled from the plan template (or the per-client override). Each item is what the agency commits to deliver under the retainer — e.g. "Weekly Software Updates", "Daily Backups", "24/7 Uptime Monitoring".

### 5. Available addons

Upsell list — services the client can request to add to their plan. Each row shows the addon name; pricing is intentionally **not** displayed (you handle that out of band).

### 6. Quick links

The agency-curated buttons (owner's manual, monthly report PDF, knowledge-base topic, etc.). Each opens in a new tab.

### 7. Task log

A list of recent time entries with month, description, type, and minutes. Scoped to the current billing period by default; the client can switch to previous periods using a dropdown.

### 8. Submit a ticket

A form with subject, body, and optional file uploads. Submitting POSTs to the agency hub.

### 9. Open tickets

A scrollable list of the client's currently open tickets and any replies the agency has posted. Resolved tickets are tucked into a collapsible **Closed** section.

### 10. Announcements (top of page)

If the agency has any active announcements, they appear above the header as dismissible banners.

### 11. Review link

A call-to-action button (typically Google review URL) that the client can click after a positive interaction. Configured per-plan or per-client in the hub.

## When data refreshes

The page renders from the most recent sync payload, cached locally on the client site. The cache is updated:

- When the agency hub pushes a sync (auto or manual)
- When the client connects for the first time

Clients can't trigger a sync themselves — the agency is always in control.

## Branding

Under **Settings → Branding** in the hub, you control:

- Agency logo
- Primary brand colour (used for buttons and the progress bar)
- Footer text

Branding values flow down with every sync.