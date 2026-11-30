---
title: "Sites"
description: "The Sites screen, what each column means, and how to deactivate a site."
---
Go to AccessBay > Sites to see the sites that use your licences. A site appears here when a customer enters a
licence key in the plugin. Until then the screen says "No sites have activated yet". Search, filters, saved views and
shareable links are described in [Search and filters](/guide/finding-things/).

## Columns

| Column | What it shows |
|---|---|
| Site | The site's address. A "Staging site" tag marks a site AccessBay treats as a staging copy. |
| Licence | A link, "Open licence", to the licence the site uses. |
| Product | The product the site's licence is for, linked to its screen, or "Unknown product" if the product no longer exists. |
| Customer | The licence's customer, name and email, linked to the customer. |
| Product version | The version of the product that last reported in. |
| Last seen | When the site last contacted AccessBay, or "Not yet". The store records it when the SDK activates the licence, validates it or fetches an update. It writes it at most once an hour. |
| Status | Active, or Deactivated. |
| Actions | The **Deactivate** button. |

Click **Last seen** or **Site** to sort by it.

## Filters

- **Status:** Active, Deactivated.
- **Staging:** Staging sites, Live sites.

## Which sites count as staging

AccessBay decides from the site's address alone. A site is a staging copy when its address:

- starts with a whole label such as `staging.`, `stage.`, `dev.`, `test.` or `local.` in front of the domain, as in `staging.example.com`;
- ends in a staging host such as `.wpengine.com`, `.cloudwaysapps.com`, `.kinsta.cloud` (staging and environment names), `.pantheonsite.io` (dev and test) or `.ngrok.io`;
- ends in the temporary domain a host documents for a new site before its own domain is connected:
  - Hostinger, `.hostingersite.com`: [temporary domain](https://www.hostinger.com/support/10085905-how-to-connect-a-preferred-domain-name-instead-of-a-temporary-one-at-hostinger/);
  - Flywheel, `.flywheelsites.com`: [temporary URL](https://getflywheel.com/wordpress-support/what-is-a-temporary-url-and-how-do-i-change-it/);
  - DreamHost DreamPress, `.dream.press`: [test before switching DNS](https://help.dreamhost.com/hc/en-us/articles/115002837508).

Local addresses (`localhost`, `.local`, `.test` and private IP addresses) count the same way. A customer's own domain that only contains one of these words, such as `stagingpros.com` or `myeasywp.com`, is a live site. So is any other host address, such as `.wpcomstaging.com`, which live WordPress.com sites use. A site on an address not listed here takes a seat like a live site until staff mark it as staging (see below).

## Mark a site as staging

When a staging copy runs on an address AccessBay doesn't recognise, staff can mark it by hand. On the **Sites** screen, or in a licence's sites list, choose **Treat as staging** on the live site and confirm. The confirmation names the licence's free-staging limit. A marked site counts against that limit and takes no seat, exactly like a site AccessBay detected. **Treat as normal site** removes the mark, and the site takes a seat again.

- **Who can:** staff with the `manage_accessbay_orders` capability (administrators and shop managers). Customers can't mark a site: the portal shows a marked site as staging, read-only, and a customer who wants the mark asks support.
- **The limit:** marking is refused, and the site stays as it was, when the licence is already at its free-staging limit, or when the licence gives no free staging (issued with **Staging sites are free** off, or **Free staging sites** set to 0). The screen shows the reason next to the site.
- **Back to normal:** unmarking is refused when the licence has no free seat; deactivate a site or raise the site limit first. A site AccessBay detected as staging from its address stays staging and can't be unmarked.
- **Record:** each mark and unmark is written to the audit log with who changed it, and shows on the licence's timeline.
- **After a deactivation:** the mark belongs to the site, not to one activation. When a marked site is deactivated and later activated again on the same licence, it comes back marked as staging, with no seat, as long as the licence is under its free-staging limit. If the limit is full by then, it takes a seat like any other site and the mark is not kept. A site that was unmarked before it was deactivated comes back as a normal site. The mark ends when staff deactivate the site (from the **Sites** screen or the licence's sites list): it then comes back as a normal site that takes a seat, and staff can mark it again. A deactivation by the customer, or from the site itself, keeps the mark. Staff can't end the mark of a site that is already deactivated: deactivating it again changes nothing, so wait until it is active again, then deactivate or unmark it.
- **One number, two names:** the free-staging limit is the **Free staging sites** setting on a licence that gives free staging, and 0 on one that doesn't. The REST API shows it as `staging_limit` on each activation row and as `staging_activations_max` on the licence detail; both are the same number.

The mark changes only how the site is counted. The site's licence checks and updates work as before.

A staging site does not use a seat when its licence was issued while the product's **Staging sites are free** switch was on (it is on by default) and the licence is under its staging limit (the **Free staging sites** setting, 3 by default; 0 turns the exemption off). The switch is copied onto each licence when it is issued, so changing it later affects only new licences; on a licence issued with the switch off, every site takes a seat. Past the limit it takes a seat like a live site. AccessBay Free and Pro treat staging sites the same way. A site that moves from a temporary domain to its own domain shows as a new live site and takes a seat.

## How often a licence can move to a new site

A licence can move from one site to another: deactivate it on the old site, activate it on the new one. To stop one
licence from being passed from site to site, AccessBay limits how often that happens. You choose how strict this is
for the whole store, and each product can follow the store or choose its own. AccessBay Free and Pro work the same way.

There are two modes:

- **Self-service** (the default). Customers move their licence themselves. Beyond the sites that hold the licence's
  seats, a licence may take a set number of new sites in a set number of days: **1 new site every 30 days** unless you
  change the settings. For example, a 1-site licence moved from site A to site B is fine; moving it on to site C is
  refused until 30 days have passed since the customer removed site A. After that, site C activates.
- **Request only.** Once every seat of the licence has been used, each further new site is refused until you reset the
  licence (see below). There is no time window: a site the licence left a year ago still counts.

A refused site sees "This licence has moved to new sites as often as the store allows for now. Ask the store to approve
the new site, or use it on a site it was active on before." The site keeps working on the sites it is still active on.

**What never counts:**

- the same site again, also with or without `www.`, another path, port or `http`/`https`;
- staging and local sites (see [Which sites count as staging](#which-sites-count-as-staging)), and sites marked as
  staging;
- sites that you (staff) or AccessBay itself deactivated: only the site owner's own **Deactivate** and the customer's
  removal in their account count;
- licences with unlimited sites, which are never limited.

Deactivating a site is never refused. A refusal only stops a new site from taking a seat: the licence is never
suspended or limited because of it, and the sites already using it keep working. A person on your team decides
whether to suspend a licence (see [Abuse flag](/guide/licences/#abuse-flag)).

**The settings** are in AccessBay > Settings > Licensing: **Site change mode** (self-service or request only), **Site
change allowance** (new sites per window in self-service, 0 to 100, default 1) and **Site change window** (days, 1 to
365, default 30). A product's own mode is set on the product (see
[Products](/guide/products/#how-often-its-licences-can-move-to-a-new-site)). A change applies at once, also to licences
you already sold, at their next activation.

**Reset a licence.** When a customer asks to move a licence and you agree, reset its site changes: sites it was
deactivated on before the reset stop counting, and the next new site can activate. Sites that are still active keep
their seats. Staff with the `manage_accessbay_orders` capability (administrators and shop managers) can reset, through
`POST /accessbay/v1/licenses/{id}/site-changes/reset`. Each reset is written to the audit log with who did it and shows
on the licence's timeline.

### Site-change requests

When the policy refuses a new site, the customer can ask you to approve it from the customer portal's **Sites** screen,
under the licence ("New site requests"). The form asks for the new site's address, an optional site of the licence to
replace and an optional reason (up to 1,000 characters). Each request then shows its state (waiting for the store,
approved, declined or cancelled) with your note, and a waiting request has a **Cancel request** button. Filing a request needs a portal sign-in from the last 15 minutes, as removing a site does; a
customer logged in to their WooCommerce account is not asked. Requests are limited to 5 an hour from one address. A customer has one pending
request per licence and site family at a time (a family is the address without `www.`, a staging prefix or a path), and
can cancel a pending request. The portal lists every request on the licence with its state and your note.

You get an email for each new request, sent to the addresses in **Email problem alerts** in Settings > Email (the site
administrator's address when none is set). Staff with the `manage_accessbay_orders` capability work the queue on the
**Site requests** screen, which you reach from a link at the top of the **Sites** screen. Choose **Approve** or
**Decline** on a request, add an optional note for the customer, and confirm. The same queue is open through the REST
API:

- `POST /accessbay/v1/site-change-requests` lists requests in one state (`pending` by default, or `approved`,
  `declined`, `cancelled`), oldest first, 50 a page.
- `POST /accessbay/v1/site-change-requests/{id}/approve` and `.../decline` decide a pending request, with an optional
  `note` for the customer. A request that was decided or cancelled already is refused and nothing changes.

**An approval** lets the licence activate on any site of that family without the site-change refusal, and it does not
expire. The seat limit still applies, except that the site the request names to replace ends when the new site first
activates, in the same step, as if the customer had removed it: it loses its paid features at its next check and does
not count against the site-change policy. **A decline** keeps the site refused; the plugin on that site is told
`request: declined` and the customer may file a new request. Either way the customer gets an email with your decision
and note.

Every request, decision and cancellation is written to the audit log (`license.change_requested`,
`license.change_decided`) and shows on the licence's timeline (`change_requested`, `change_decided`), so the licence's
history keeps who asked, who decided and when. While a request is pending, the plugin on the refused site is told
`request: pending`. A privacy export includes the customer's requests; a privacy erase replaces their addresses with
`erased.invalid` and removes the reasons and notes. Requests work the same in AccessBay Free and with AccessBay Pro.

Each refused activation is also recorded as the `licensing.activation_refused` event, with the licence, the site's
domain and the reason, never the full address.

## Approve site requests and see a licence's site changes

In AccessBay Free and Pro, the link **Site requests waiting for a decision** at the top of the **Sites** screen opens the requests customers have sent (pending by default). Each has the new site, the site it replaces, the reason and **Approve** and **Decline** buttons, both with an optional note for the customer. The licence page has a **Site changes** panel: the mode that applies, the sites counted against the allowance, the next reset date and every site the licence has had. **Reset site changes** (after a confirmation) lets it move again. A licence flagged for abuse shows a "Flagged for review" badge and **Clear flag**. In **Settings > Licensing** you set the mode, allowance, window and the abuse threshold and window; a product's **Sites** tab can override the mode.

## Deactivate a site

Select **Deactivate** in a row and confirm "Deactivate site". The site stops counting toward the site limit
right away. It can activate again with the licence key.

A customer does the same in the portal's **Sites** view. Its confirmation ("Remove *site address*?") says that paid
features on the site turn off at its next check, within about a day, that **Activate** with the key turns them back on,
and that a lapsed licence cannot activate the site again. The portal shows "Last seen *date*" under each site, with
", probably gone" after 30 days; see [Moving a site](/guide/moving-a-site/).

A site that you or the customer (in their account) removed also loses its paid features at its next licence check, at
most a day later. The site is told "This site was removed from the licence in the account or by the store. Activate
the licence again to use it here." It keeps the key, and its plugin's automatic update check never activates it again
by itself, so the seat stays free. Entering the key and selecting **Activate** on the site brings it back, when a seat
is free. This works the same in AccessBay Free and Pro.

A customer removes a site in their account (the portal's **Sites** screen) only with a recent sign-in: one opened from an
email link in the last 15 minutes, or their logged-in WooCommerce account. With an older link, **Deactivate** removes
nothing and emails them a fresh sign-in link to the address on file; they open it and select **Deactivate** again. The
REST answer is `403` with the code `accessbay_portal_fresh_session_required`, and `POST /portal/fresh-link` sends the
link. Removing a site from wp-admin is not affected.

A site the site's own owner deactivated (its **Deactivate** button, an uninstall, or "Free the seat" chosen on a copy
of the site) is not treated this way: it only stops counting toward the site limit.

When an activated site reports that it now runs at a different address (for example a copy of the site sharing the same
activation), AccessBay writes that address to the audit log once, as a sign that a copy uses the activation. The address
never decides anything. At most 16 different addresses are kept per activation; after that, new ones are not written,
and the site's checks and updates go on as normal. If the audit log can't be written, the site's check still succeeds.
