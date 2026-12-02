---
title: "Orders"
description: "The Orders screen, what each column and status means, and how to filter orders."
---
Go to AccessBay > Orders to see the orders AccessBay knows about. The list is read-only and shows the newest order
first. Orders from WooCommerce and from checkout appear here as they are placed. Search, filters, saved views and
shareable links are described in [Search and filters](/guide/finding-things/).

## Columns

| Column | What it shows |
|---|---|
| Order | The order number. Select it to open the order. |
| Customer | The buyer's email address. |
| Source | Where the order came from: WooCommerce, AccessBay checkout, Manual or API. |
| Payment | Where the money stands. A "Disputed" tag appears next to it when the buyer has opened a dispute. |
| Licences | Whether AccessBay has issued the licences for the order. |
| Total | The order total in its currency. |
| Placed | The day the order was placed. |

You can hide any column with the columns button. This list has no sort by column.

## Order totals

Totals, line amounts and payments show in the order's own currency with that currency's number of decimals: a
¥1,000 WooCommerce order shows ¥1,000, a $49 order $49.00 and a KWD order three decimals, such as KWD 1.234. The
WooCommerce products screen shows prices the same way. This comes with the free AccessBay plugin; AccessBay Pro does
not change it.

## Payment

- **Pending:** the payment has not come in yet.
- **Paid:** the payment came in.
- **Partly refunded** and **Refunded:** part of the money, or all of it, went back to the buyer.
- **Charged back:** the buyer's bank took the money back.
- **Cancelled:** the order was cancelled.

## Licences

- **Not issued:** no licence has been issued yet.
- **Partly issued** and **Issued:** some or all of the order's licences have been issued.
- **Partly revoked** and **Revoked:** some or all of what was delivered has been taken back.
- **None needed:** the order has nothing to deliver. This is also what an order shows when AccessBay will never issue
  for its lines because License Server probably licensed them, or because it was placed before its product was connected
  (see [If you used License Server before](/guide/woocommerce/#if-you-used-license-server-before)). **Retry** on such
  an order is refused with that reason and the WP-CLI command for issuing a licence by hand.

**Revoking access on a free order.** A WooCommerce order with a total of 0 (a free product or a fully discounted cart)
has no charge, but you can still revoke its licences. Once the order is paid, the same **Revoke access** action takes
the licences back, and repeating it changes nothing. An order that is not paid yet cannot be revoked, and neither can a
free manual or imported order. If you set a free WooCommerce order to **Refunded** in WooCommerce, AccessBay revokes its
licences once, because WooCommerce makes no refund for an order with nothing to pay. An order AccessBay holds no licence
for is left as it is.

**Refunds and the licence key email.** A refund that takes a licence back, a lost dispute (charged back), voiding or
revoking ends that licence, and from then on its key is never emailed: not in a licence key email that is still
waiting to go out, not in an automatic retry, and not when you **Resend** the email from AccessBay > Email log. If the
order has other licences that are still live, the email lists only their keys. If none are left, nothing is sent, and a
resend is refused with the reason in words. A licence you suspended and that was then refunded has ended too. A
suspended or expired licence that is still paid for keeps its key, and it is still sent. This is the same in
AccessBay Free and with AccessBay Pro; see [Email](/guide/email/#the-email-log).

**Chargeback amounts.** When Stripe for WooCommerce reports a dispute, AccessBay reads the amount in Stripe's own
smallest unit and converts it to the currency's standard unit before it records the chargeback. This matters for a few
currencies: Stripe sends Icelandic króna and Ugandan shilling with two decimals (a 50 ISK dispute arrives as 5000) and
Malagasy ariary with none. An amount that is not a whole unit after conversion, or a currency AccessBay does not know, is
not rounded or guessed: the dispute is refused, an alert names the order, and you record it by hand. This is the same
in AccessBay Free and with AccessBay Pro.

## What buyers see after paying

**The key comes in seconds.** When the thank-you page asks for a paid WooCommerce order whose licences are not issued
yet, AccessBay issues them in that same request and the page shows the key at once, instead of waiting for the next
background run (about a minute). It does this only for an order paid within the last hour, for the page that holds the
order's key, and never issues a key twice: if two pages ask at once, or the background jobs are on the same order, one
of them issues and the others find the key issued. If issuing in the page fails, the page keeps its calm waiting state (and, once its wait is over, says the keys are being prepared) and
the background jobs finish the order as before; nothing about the error is shown to the buyer. The page never waits
long on a busy database: after a few seconds it leaves the order to the background jobs, and it tries again at most
every 3 minutes. An order cancelled, refunded or failed in WooCommerce is left to the background jobs. This is the same in
AccessBay Free and with AccessBay Pro.

**While the key is made,** the thank-you page shows a calm state in a polite live region (focus is never moved). Until the shop has answered, and while its answer cannot be fetched, it says only "Checking your order…", because the page also opens for orders that are not paid yet (bank transfer, cheque). Once the shop says the order is paid it reads "Payment received. Thank you!", "Creating your licence key, this usually takes a few seconds." and "We'll also email it to you.", with a slowly pulsing bar that stays still for visitors who prefer less motion; an order waiting for payment shows its own note instead: "Your licence key will be emailed as soon as your payment is confirmed.". After 30 seconds it says "Still working. You can close this page: the key will be in your email and in My Account › Licences and downloads.", with a link to the account page when one is set.

The thank-you page and the customer portal tell the buyer where the licence email stands, in one of five states: on its way, sent (not confirmed yet), delivered, not delivered, or not sent (the shop's email is still being set up). The address is shown with the middle of the name hidden and the whole domain kept, for example `j***@gmial.com`, so a typo in the domain is easy to spot.

- **Right after paying.** The state appears on the thank-you page only for the buyer who has just paid, within an hour of payment, or who is signed in to the account that owns the order. Anyone else gets the same "not found" answer as for an order that does not exist. While the key is not ready yet, the page says why: waiting for payment, being prepared, cancelled, payment reversed, licence ended, or a delivery problem.
- **What the thank-you page says.** Beside the keys it reads, by state: "We are emailing your keys to j***@gmial.com. It is on its way."; "We sent your keys to j***@gmial.com. The mail service has not confirmed delivery yet. Nothing arrived? Check spam, and save the keys below."; "We emailed your keys to j***@gmial.com and the mail service reports it delivered."; "We could not deliver the email to j***@gmial.com. Save your keys from this page now; you can also ask for the email again from your account."; and, while the shop's email is still being set up (a test shop), "This shop is still being set up, so it hasn't emailed your keys. They are shown here; save them now." After the first hour the page names no address and claims nothing was sent: "We send licence keys to the email address on the order. Nothing arrived? Check spam, then sign in to your account or ask for a sign-in link."
- **What the thank-you page says when there is no key to show.** Each case has its own title and text, never a blank section:
  - *Waiting for payment* (bank transfer, cheque, or an order in Processing with no payment recorded): "Your licence key will be emailed as soon as your payment is confirmed." The page stops checking and keeps
    this text. When the payment clears, the buyer reloads the page or finds the key in the email and in their account.
  - *Cancelled*, *payment reversed* or *licence ended*: a title that says which, the order number and the support address.
  - *Some licences ended* (for example one line was refunded): the notice says so and the licences that still work are
    listed under it with their keys.
  - *The key comes from elsewhere:* when every AccessBay line on the order was licensed outside AccessBay (License Server is on
    for the product, or the order was paid before the product was connected), the page says "Where to
    find your licence keys": the licence does not come from this page; look in the email after paying and in the account on
    the store, and write to the support address if it is not there. It never asks the buyer to sign in for a key
    AccessBay does not hold.
  - *After the first hour,* or when the page can't tell which order it is, it says the keys were emailed and links to
    the account. A buyer who comes back to the thank-you page after the first hour is shown this notice, not their keys:
    they sign in from the link or the account page. This replaces an earlier behaviour where a portal session for any
    order could list keys on that page.
  The messages are announced to screen readers as they appear.
- **Copy and save the keys.** Under the keys, **Copy all** puts every key on the clipboard, one line per licence, and **Download as .txt** saves them as `accessbay-licence-keys-order-<number>.txt`. The file is built in the buyer's browser and is not uploaded. Each action is confirmed in words ("All licence keys copied.", "Licence keys saved as a text file.").
- **How long a link keeps them signed in.** A sign-in link from email (the portal's "email me a link" form, which also
  answers a lost key) keeps the buyer signed in to the portal for 24 hours after they open it; then they ask for a new
  link. A link to one order keeps them signed in to that order for 24 hours too. A buyer who is logged in to their
  WooCommerce account on the store needs no link: the portal stays open as long as that login, up to 7 days.
- **The fresh-link step.** Removing a site from a licence needs a sign-in from the last 15 minutes. When the link was
  opened earlier, the click on **Deactivate** removes nothing and sends a new sign-in link to the address on file
  instead, and the portal says "For your safety we need a fresh sign-in. We sent a link to j***@example.com." with a
  **Send the link again** button. The link only ever goes to the buyer's own address, at most once per 15 minutes and
  within the same limits as the "email me a link" form. Buyers logged in to their WooCommerce account are never asked.
- **In their account.** On the Licences screen of the portal, each order gets one line, for example "Key emailed to j***@gmial.com on 20 Nov, delivered". The other lines read "not confirmed delivered yet", "was not delivered", "is on its way" and "has not been sent: the shop is still being set up".
- **Email it again.** Next to an order whose email was sent, delivered or has failed, the owner sees an **Email it again** button. It goes to the address the order was first sent to, never to a new one, and says in words what happened: sent again; limited (3 requests per order per hour, with the seconds to wait); or refused, because every licence on the order has ended, the first email is still going out or was stopped by the shop, or the address is on the email suppression list. Only you can lift a suppression, from the email log. Licences that have ended are left out of the email.
- **Refunds and bank transfers.** WooCommerce's refund email and the buyer's view-order page say that the licence has ended and its key no longer works. For an order on hold, they say the key is emailed once the payment has arrived. These lines appear only on orders for which AccessBay issues, or issued, a licence key.

Free and Pro behave the same: nothing here needs a setting.

## New version emails in the buyer's account

On the Downloads screen of the portal, each licence has a switch, **Email me when a new version is out**. It is off until the buyer turns it on, and it belongs to the buyer and the product, not to one licence: turning it on for a product covers all of that buyer's licences for it. A buyer who turns it on or off sees "We will email you when a new version is out." or "New version emails are off." read out in the page's status line; if the save fails, the switch stays as it was and the page says why.

- **Who can change it.** Only a buyer signed in to the portal (by email link or WordPress account). A buyer who opened the portal from an order link can read the setting but not change it.
- **What it controls.** Only the email for a later stable release. The very first stable release of a product is emailed once to every buyer who bought before it, whatever the switch says. Beta releases are never emailed. Each email has a stop link, and the buyer is mailed at most once per release.
- **Store-wide off.** The store setting `release_emails_enabled` (on by default, in the email group of the settings API, for staff who manage settings) stops all of these emails when it is off. The buyer's switch is still saved, and a release published while it was off is never emailed later.

Free and Pro behave the same.

## Emails

An order's page has an Emails panel for people who can manage orders. It lists every email AccessBay queued for the order: the subject, the address, the status, how many times it was tried and the class of the last failure. The address is masked unless you can refund orders.

- **Retry** puts a failed, held or waiting email back in the queue now.
- **Resend** sends a new copy of a sent, failed or suppressed email, written again from current data. You give a reason, which goes in the audit log. A licence email whose licences have all ended is not sent, and AccessBay tells you why.
- **Send to a corrected address** is a field in the Resend dialog. The new copy goes to that address instead of the original. If the corrected address is on the suppression list you confirm a second time to unblock it. The audit log records that the address was corrected, not what it is.

A resend is limited to 5 per email per hour.

## Filters and search

- **Source:** WooCommerce, AccessBay checkout, Manual, API.
- **Payment:** Pending, Paid, Partly refunded, Refunded, Charged back, Cancelled.
- **Licences:** Not issued, Partly issued, Issued, Partly revoked, Revoked, None needed.

Each filter takes several values, and different filters combine. For example, "Payment: Paid, Partly refunded" together
with "Licences: Not issued" lists paid orders whose licences have not been issued.

The search box finds an order by its number or by the buyer's email address.

## A customer's downloads

A customer's screen has a **Downloads** section, for people who can manage orders. It lists what that customer downloaded, newest first, ten to a page: the product, the version, the licence (its last four characters), the time and where the download came from (Site update, Customer account, WooCommerce account or Direct link). It shows only this customer's downloads, never another customer's.

The client address shows only for people who can view activity (the `accessbay_view_activity` capability, which administrators have). Everyone else sees the same list without it. Downloads are kept for the **Download log retention** setting; older rows leave the list.

Free and Pro behave the same.
