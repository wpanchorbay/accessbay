---
title: "Moving a site"
description: "How a customer moves a licence to a new site, what happens to the old site, and what Last seen tells you."
---
A licence has a set number of seats. To use it on a new site, free a seat on the old one first. This works the same in
AccessBay Free and Pro.

## For the customer

1. Open the customer portal and go to **Sites**. Each site that uses the licence shows when it was activated and
   "Last seen" (the day the site last contacted the store).
2. Select **Deactivate** beside the old site. A confirmation asks "Remove *site address*?" and says:
   - paid features on that site turn off at its next licence check, within about a day;
   - entering the licence key in the plugin and selecting **Activate** turns them back on;
   - if the licence has lapsed, the site cannot be activated again.
3. Select **Remove site** to confirm, or **Cancel** (or Esc) to keep it. Cancel is focused first.
4. On the new site, enter the licence key and select **Activate**.

The seat is free as soon as you confirm.

## When a new site is refused

If the plugin says a new site is not allowed yet, ask the store to approve it. In the portal's **Sites** screen, under
the licence, fill in **New site requests**: the new site's address, optionally the site it replaces (that site stops
using the licence when the new one starts) and optionally a reason. Select **Ask for approval**. The request shows
"Waiting for the store" until the store decides, and you get an email with its answer; a declined request shows the
store's note. Select **Cancel request** to withdraw a request that is still waiting. You can have one waiting request
per site. If your sign-in link is more than 15 minutes old, the portal emails you a fresh one and asks you to open it
before you ask again.

A customer whose link only lets them see and download (the portal then says "This link lets you see and download your
licences, not change your sites") signs in again by email, or logs in to their account, to remove a site.

## Last seen

**Last seen** is the day a site last contacted the store: when it activated the licence, validated it or fetched an
update. The store writes it at most once an hour. It shows in two places:

- the customer portal, under each site. A site not seen for more than 30 days reads "Last seen *date*, probably
  gone". A site that has never reported reads "Not seen yet";
- the **Last seen** column of AccessBay > Sites (see [Sites](/guide/activations/)), which you can sort.

AccessBay never removes a site because it has not been seen. A seat stays in use until the site is deactivated by the
customer or by you, so "probably gone" is a hint for the customer to remove it, not an action.

## For you

- You can deactivate any site from AccessBay > Sites. A site that you or the customer removed loses its paid features
  at its next check, and its plugin never activates it again by itself. See
  [Deactivate a site](/guide/activations/#deactivate-a-site).
- How often a licence may move to a new site is a store setting; see
  [How often a licence can move to a new site](/guide/activations/#how-often-a-licence-can-move-to-a-new-site). A
  customer's own removal counts toward it; one you or AccessBay made does not.
- When a customer's new site is refused, they ask you from the portal (see [When a new site is refused](#when-a-new-site-is-refused)).
  You approve or decline in AccessBay > Sites, or reset the licence's site changes so the next new site can activate; see
  [Site-change requests](/guide/activations/#site-change-requests). The mode (self-service or request only) can be
  set for the store and per product, and it applies to licences you already sold.
- A licence refused on many different sites in a short time is flagged for you to review; nothing is suspended
  automatically. See [Abuse flag](/guide/licences/#abuse-flag).
- A moved site that runs a copy of the old one is handled on the site; see
  [What your buyers see on a copy or a moved site](/guide/licence/#what-your-buyers-see-on-a-copy-or-a-moved-site).
