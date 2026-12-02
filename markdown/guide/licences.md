---
title: "Licences"
description: "The Licences screen, what each column and status means, and how to filter licences."
---
Go to AccessBay > Licences to see the licences you have issued. AccessBay issues them automatically when an order is
paid. Until the first one exists the screen says so. Search, filters, saved views and shareable links are described in
[Search and filters](/guide/finding-things/).

## Columns

| Column | What it shows |
|---|---|
| Licence | The licence key, masked so only its last four characters show. Select it to open the licence. An "Imported" tag marks a key that was imported rather than created by AccessBay. |
| Product | The product the licence is for, linked to its screen, or "Unknown product" if the product no longer exists. |
| Customer | The customer's name with their email under it (or just the email), linked to the customer. |
| Status | The licence's status. See below. |
| Sites | How many sites use the licence out of how many it allows, for example "3 of 5", or "3 of unlimited". |
| Expires | The day the licence ends, or "No expiry". |
| Created | The day the licence was created. |
| Copy | A button that copies the whole licence key. It shows only for users who may reveal keys. |

Click **Expires** or **Created** to sort by it.

## Statuses

- **Not started:** the licence's access has not begun yet.
- **Active:** the licence gives access now.
- **Expired:** its access has ended. The buyer's portal says "Expired on" and the date, and tells them to buy again in
  your store and enter the new key. It promises no renewal, and links to your store's home page when it knows it.
- **Suspended:** it is on hold, either because someone put it on hold or because of a dispute.
- **Revoked:** someone withdrew it.
- **Cancelled:** no purchase counts toward it any more, for example because all of them were reversed.

## What refunds, revokes and disputes do on the customer's sites

AccessBay Free and Pro both act on the customer's sites the same way. Each site learns the change at its next licence
check (at most a day later), or at once when someone selects **Check again** on its licence screen.

| What happens | Paid features on the site | Updates and downloads |
|---|---|---|
| Full refund (every purchase in the licence refunded, so the licence is **Cancelled**) | Off. The signed answer lists no entitlements. | Stop. |
| You revoke the licence | Off. The signed answer lists no entitlements. | Stop. |
| A payment dispute is opened | Stay on. The licence is on hold (**Suspended**). | Stop while the dispute is open. |
| The dispute is won | Stay on. The hold ends. | Start again. |
| The dispute is lost | Off, as for a refund. | Stop. |

A partial refund that leaves at least one purchase counting keeps the licence and its paid features. A licence you put
on hold yourself works like an open dispute: features stay, updates stop.

## Abuse flag

AccessBay Free and Pro both watch for a licence key being tried on many sites. Each time the licence server refuses to
activate a licence on a site (the licence's sites are all used, the site-change limit is reached, or the licence is
unavailable or expired), AccessBay records the licence, the site's domain, the reason and the time. It never records
the site's IP address.

When more different sites than **Refused sites before a licence is flagged** (default 2) were refused within the
**Flag window** (default 24 hours), the licence is flagged. Both are under AccessBay > Settings > Licensing (see
[Plugin settings](/guide/plugin-settings/)). With the defaults, a third different site refused within 24 hours flags
the licence; the same site refused again counts once.

What a flag does and doesn't do:

- **Nothing happens to the licence.** It is not suspended, limited or changed, and its sites keep working. You decide
  what to do, for example contact the customer or put the licence on hold yourself.
- **The owner gets a neutral security email** that names no site, at most once per licence every 7 days. See
  [Licence security notice](/guide/email/#licence-security-notice).
- **It is audited**: the flag as `license.abuse_flagged`, with the number of sites counted.

A flagged licence shows a **Flagged for review** badge on its page, in the **Site changes** panel (see
[Site changes on the licence page](/guide/activations/#approve-site-requests-and-see-a-licences-site-changes)), with a
**Clear flag** button. The REST API carries it too: the licence list and the licence detail carry `abuse_flag` (when it
was flagged, how many sites were counted and when the owner was last emailed; `null` when the licence isn't flagged),
and `flagged=true` on `POST /licenses/search` lists only flagged licences. **Clear flag**, or
`POST /licenses/{id}/abuse-flag/clear` with the licence's ID, needs the same capability as the other licence admin
routes and is audited as `license.abuse_flag_cleared`. After a clear, refusals from before it no longer count, so the
licence is flagged again only if new refusals pass the threshold. The 7-day gap between emails still applies.

Refused activations are deleted after 90 days by a daily job, and when the customer's personal data is erased.

## Filters and search

- **Status:** Not started, Active, Expired, Suspended, Revoked, Cancelled.
- **Key source:** Created by AccessBay, Imported.
- **Product:** one or more of your products. A link with `?product=` in the address opens the list already filtered.

The search box finds a licence by the last four characters of its key, or by the whole key pasted in. A
pasted key is looked up and never saved or shown back. The search also finds licences by the start of a
customer's email, first or last name, full name or company (the 500 newest matching customers at most).

## Test licences in the customer portal

A licence made by a test order is marked **Test**. A customer's portal lists live licences always. It lists test licences only while AccessBay is in test mode, or in the order link of that test order itself, where they carry a "Test" label. Downloads, key reveal, split and merge, and "Email it again" follow the same rule. Once the store is live, a customer can no longer see or use a test licence from their account.

A live licence can exist while the store is still in test mode, for example when a buyer paid with real money. Such a licence does not work until you switch to live mode. The portal says so beside it: "Your licence key will start working shortly. You do not need to do anything." The licence email says the same. In the portal's REST answer the licence carries `starts_later: true`.

## History

Each licence has a **History** list on its screen, newest first. Besides issuing, extending, site changes and notes, it shows two kinds of event that the licence's sites cause on their own:

- **Licence check.** A site asked whether the key is valid. History keeps **one row per site per day** (a day runs from midnight to midnight UTC), however often the site checks: a second check on the same day writes nothing, and the next day writes a new row. The row shows the time and the site's address.
- **Package downloaded.** A package was downloaded under the licence. The row shows the product, the version and where the download came from: Site update (a site's update check), Customer account, WooCommerce account or Direct link. The same download is in the download log, which also keeps the client address.

A check that fails is kept too, with "Check failed:" and the reason: the site is not activated on the licence (`unknown_site`), someone ended that site's activation (`site_ended`), or the licence's own status when it gives no access (for example `expired`, `suspended` or `revoked`). Each reason is kept once per site per day.

History follows the **Licence timeline retention** setting (in the Logging settings): rows older than that many days are deleted, and `0` keeps them for ever. A deleted row simply leaves the list, and **Show older** keeps working.

Free and Pro behave the same: nothing here needs a setting beyond the retention one.
