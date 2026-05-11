---
title: Contacts & Notifications
excerpt: Multiple contacts per client, claimed email domains, and per-contact email subscriptions.
---
# Contacts & Notifications

Most agency clients aren't a single mailbox. They are a small group of humans — an owner, a marketing lead, a developer, a billing contact. Agency Beta stores all of them as first-class **client contacts**, so each category of mail can fan out to exactly the right people.

This page covers what you can configure and how the routing rules work. For the underlying repeater UI, see [Managing Clients → Contacts](/docs/managing-clients#contacts).

## Where to manage contacts

**Clients → click a client → Contacts tab**.

The tab has two sections:

1. **Contacts** — repeater of people at this client. Name, email, role, primary flag, and per-contact email subscriptions.
2. **Claimed email domains** — repeater of domains the client owns. Used for inbound email matching.

## Email subscriptions

Each contact has five toggles, all off by default:

| Subscription | What goes out |
|---|---|
| **Renewal reminders** | Heads-up that the plan is approaching its end date, sent on the team's configured lead time (e.g. 14 days out). |
| **Monthly reports** | The client's monthly summary — hours, tickets, deliverables. |
| **Incident alerts** | Real-time alerts when an open incident is recorded against the client site. |
| **Security alerts** | Critical-severity entries from the Security Audit log for this client. |
| **Announcements** | Per-client announcements you publish from Agency Beta. |

Toggle whichever apply per contact. The collapsible **Email subscriptions** section keeps the form readable when most contacts only need one or two.

## Fan-out rules

For each category of mail, Agency Beta picks recipients in this order:

1. **Subscribed contacts.** Every contact at this client with the relevant `receives_*` toggle on.
2. **Primary contact (fallback).** If no contact is subscribed, mail goes to the contact marked **Primary**.
3. **Legacy email (last-resort fallback).** If there is no primary contact either, mail goes to the legacy `Client.email` field.

This means you can adopt the new contacts model gradually — clients you haven't migrated yet still get mail at the legacy address, while clients you've cleaned up get fan-out to the right humans.

## Primary contact

Exactly one contact per client can be marked **Primary**. Setting a new primary automatically demotes the previous one. The primary contact:

- Receives mail when no one is subscribed to a given category (fallback).
- Is shown by default in the client list and in command-palette quick-launch results.
- Is the implicit "who do I contact?" answer in audit / hand-off contexts.

## Claimed email domains

Add a domain like `acme.com` to claim it for this client. The matcher rules:

1. **Exact contact match wins.** If `someone@acme.com` is a known contact at any client, mail or correspondence from that address routes to that client.
2. **Domain match next.** Otherwise, the domain part of the email is looked up against claimed domains. A match routes to the client who owns the domain.
3. **Public mailboxes are skipped.** `gmail.com`, `yahoo.com`, `icloud.com`, `proton.me`, etc. are never matched — they are personal, not client-owned, and matching them would be wrong.
4. **Unique per team.** Two clients in your team can't both claim `acme.com`. The form will surface the conflict at save time.

Mark one domain per client as **Primary** to indicate "this is the canonical domain" — used as a hint when guessing a client's domain in onboarding flows.

## Auto-discovered contacts

You don't always have to add contacts by hand. Two sources auto-populate them:

### CMS plugin sync

The Client View plugins (Agency Client View on WordPress, Drupal Client View on Drupal) periodically post the site's user accounts to Agency Beta. New users appear under the **Contacts** tab with `source = wp_plugin` or `drupal_plugin`. Agency Beta fills in **email**, **name**, and **role** if those fields are blank — it never overwrites information you've already entered.

### Same-domain match

If a new email address comes in that doesn't match any contact, but its domain matches a claimed domain, Agency Beta adds it as a contact with `source = email_match`. You can then promote, edit, or delete it normally.

In both cases, auto-discovered contacts have all subscription toggles **off** — you opt them in deliberately.

## Renewal reminders — end-to-end

This is the most common use of the contacts model. To enable renewal reminders:

1. **Team Settings → Notifications**: turn on **Renewal reminders** for your team and set the lead time (typical: 14 days).
2. **Client → Contacts**: for each contact who should be reminded, turn on **Renewal reminders**.
3. **Client → Details**: confirm **Plan End** is set correctly. Mail goes out at `Plan End − lead time`.

When the daily renewal-reminder job runs:

- It picks every active client whose plan-end is within the lead window.
- It sends an **agency-side** copy to your team's `agency_email` (one per client, so you can see what your customers are getting).
- It fans out the **client-side** copy to every subscribed contact (or falls back per the rules above).

To opt a single client out without disabling the whole team, set the client's status to **Inactive**, or remove every subscribed contact from the renewal toggle.

## Things to watch

- **Don't claim a public mailbox domain.** Adding `gmail.com` does nothing — the matcher skips it on purpose.
- **Don't expect Helpwise sync.** The Helpwise integration is on hold — auto-discovered contacts only come from the CMS plugin sync today.
- **Bulk edits.** There's no bulk "subscribe everyone to monthly reports" yet. Toggle per contact, or use the import/export tools.
