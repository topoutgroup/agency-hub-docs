---
title: Sign in to Agency Beta
excerpt: First sign-in, team setup, and inviting agency staff.
---
# Sign in to Agency Beta

Agency Beta is a **hosted product**. There is nothing to install on your agency's own server. You sign in to your team's URL with email + password (or your SSO provider, if configured) and start using the dashboard.

## Requirements

| What you need | Why |
|---|---|
| A team account | Provisioned when you sign up; one team per agency |
| A modern browser | Chrome, Firefox, Safari, or Edge — current major version |
| An email address per staff member | Each user signs in with their own email |
| Outbound HTTPS from each client site | The hub pushes data to client sites and receives tickets back |

## First sign-in

1. Open your team's Agency Beta URL (sent in the welcome email).
2. Sign in with the credentials you set during signup.
3. You land on the **Clients** dashboard. It is empty until you add your first client.

If your team uses SSO, the welcome email links to a tenant-specific login page. See **Account → Team SSO** to configure SAML for your team.

## Confirm your team profile

Open the team menu (top right) and step through the settings panels:

| Panel | What to set |
|---|---|
| **General** | Team name, time zone, primary contact email — used as default sender for renewal reminders and reports. |
| **Branding** | Upload your agency logo. Used in client-facing emails and on the care plan page rendered by the Client View plugin. |
| **Notifications** | Default toggles for renewal reminders, monthly reports, security alerts, and announcements. Per-client and per-contact overrides come later. |
| **Integrations** | Connect Stripe, HubSpot, Nifty, SuiteDash, WP Umbrella, time-tracking, etc. Each integration has its own page under [Integrations](/docs/integrations-overview). |
| **Client Plugin Settings** | Global defaults pushed to every client site — for example, whether clients can deactivate the plugin themselves. |
| **Subscribe** | Your Agency Beta plan and billing details. |

## Invite your team

1. Open the team menu → **Team Settings → Members**.
2. Click **Invite Member**.
3. Enter the staff member's email and pick a role.
4. They receive an email with a link to set their password and sign in.

Roles:

- **Owner** — full access, billing, can delete the team
- **Admin** — full access except billing
- **Member** — manage clients, plans, hours, tickets; cannot edit team settings

## What's next

- [Install Client View](/docs/install-client-view) on each client site.
- [Connect Hub to Client](/docs/connecting-agency-to-client) — generate an API key and pair the two.
- [Add your first client](/docs/managing-clients) and attach a care plan.

> 📘 **No agency-side server work.** You do not run Agency Beta on your own infrastructure. The only software your agency installs is on each client's site, via the [Client View plugin](/docs/install-client-view).
