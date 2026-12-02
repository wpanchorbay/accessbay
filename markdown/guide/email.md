---
title: "Email setup"
description: "How AccessBay sends email, how to add email providers, what happens when one fails, and what the email logs keep."
---
AccessBay sends its own emails, such as the licence key after a purchase, through a list of email providers. You
choose the providers and their order. The list starts with one provider, WordPress mail (`wp_mail`), so email works
before you set anything up.

## Start with wp_mail

`wp_mail()` is WordPress's own mail function. AccessBay uses it by default, and it works with any SMTP or
email-service plugin that routes `wp_mail()` through a mail service. If you already have such a plugin, you don't
need to change anything.

AccessBay never replaces `wp_mail()` for the rest of your site. Mail that AccessBay sends through `wp_mail` comes from
the provider's **From name**, or from the site name if the provider has none. Health alert emails and mail-delivery alert emails use the same sender: the enabled WordPress (`wp_mail`) provider's From name and From address, or else the first enabled provider that has a From address. With none, they use the site name and WordPress's default address. Your other plugins send mail as they did before.

To change the sender, go to AccessBay > Settings > Email providers, select the pencil (**Edit WordPress (wp_mail)**)
on that row, and fill in **From address** and **From name** under **Sender**. Leave both empty to use the site's
default address and the site name. The same fields are on every provider.

Many hosts deliver mail from PHP poorly or not at all. With `wp_mail` alone, AccessBay can only report that WordPress
accepted an email. It can't say whether the email arrived.

## Why add a second provider

If `wp_mail` is your only provider and it fails, nothing else takes over. A backup provider lets AccessBay send the
email another way. The Email providers screen shows an "Add a backup email provider" message while `wp_mail` is the
only one, and the "AccessBay email delivery" check in Site Health warns about the same thing.

A customer who buys a licence still sees the licence key and download links on screen after the purchase, so a
failing provider doesn't leave them stuck.

## Add a provider

1. Go to AccessBay > Settings > Email providers.
2. Select **Add provider**.
3. Pick the service you will send through, then select **Continue**. The services show as cards in two columns, each
   with its logo. **WordPress email (wp_mail)** comes first, across the full width. Its card says it hands mail to
   WordPress's own mail function with no account needed. If another SMTP plugin, such as WP Mail SMTP, FluentSMTP or
   Post SMTP, should send your site's mail, choose this one. The others are named for how AccessBay reaches them, for
   example **Twilio SendGrid (API)**, **Mailgun (API)** and **SMTP2GO (API)**.
4. Fill in the form. It has groups: **Sender** (**Name**, **From address**, **From name**; the last two are
   optional), **Connection**, **Login details** and, for providers that report delivery, **Webhook**. **Back** returns
   to the list of services.
5. Select **Save and test**. AccessBay saves the provider and runs a connection test. If the test fails, the dialog
   stays open and shows the reason, so you can fix the fields and try again. **Save** stores the provider without a
   test.

The **Status**, **Last check** and **Last test** columns of the table show the results.

AccessBay stores keys, tokens and passwords encrypted and never shows them again. To change one, open the provider
with **Edit** and enter the new value.

Each provider also needs its sender or sending domain verified in the provider's own account. Without that, the
provider can refuse to send.

You can add as many providers as you like. Each has its own page with the steps to get its key and the values to enter:

- [Twilio SendGrid](/guide/providers/sendgrid/)
- [Mailgun](/guide/providers/mailgun/)
- [Postmark](/guide/providers/postmark/)
- [Resend](/guide/providers/resend/)
- [Brevo](/guide/providers/brevo/)
- [SMTP2GO](/guide/providers/smtp2go/)
- [ZeptoMail](/guide/providers/zeptomail/)
- [SMTP](/guide/providers/smtp/), including Google Workspace, Microsoft 365 and your host's mail server
- [WordPress (wp_mail)](/guide/providers/wp-mail/)

[Email providers](/guide/providers/overview/) helps you choose one.

## Test a provider

There are two tests. Both are buttons in the **Actions** column of the Email providers table.

- **Test connection** checks the provider's key or login. For most types it sends no email. WordPress mail
  (`wp_mail`), ZeptoMail and SMTP2GO can't check without sending, so for them it sends a test email to your own admin
  address.
- **Send test email** (the send button in the row) opens a dialog titled "Send a test email via" the provider's name.
  The **Send to** field starts with your own address, and you can use any address. It sends one short test email
  through that provider only. If it fails,
  no other provider takes over. AccessBay refuses an address on the Blocked addresses list. Each admin can send 10 an
  hour, and the whole site has a cap per hour as well. The email shows in the Email log as a test.

If a test fails because of the address, the rate limit or a refused message, the provider's health stays as it was.

## Webhooks

A webhook lets a provider tell AccessBay what happened to an email after it accepted it: delivered, bounced or
complained about. Without it, the email stays at "Sent".

For every provider that supports webhooks, the Email providers screen has a **Webhooks** card. It shows a **Webhook
URL** for that provider with a copy button. Paste it into the provider's webhook settings, then enter the matching
secret in AccessBay as described on the provider's page. AccessBay refuses a webhook that fails the check.

`wp_mail`, SMTP and ZeptoMail have no webhook.

## How failover, retries and alerts work

**Order.** AccessBay tries the providers in the order of the table. Use the **Move up** and **Move down** buttons to
change it. The first provider that accepts the email wins.

**Failover.** If a provider fails, AccessBay tries the next one straight away. After three failures in ten minutes,
AccessBay pauses that provider for five minutes. The pause doubles each time up to an hour, and the **Status** column
shows "Paused until" the time. A provider is also paused at once if its key is refused or its account is suspended. It is
tried again after you change its settings or **Test connection** passes. If its credits or quota run out, it is
paused until the provider resets them or for an hour, and AccessBay records an alert at once. Each time a
provider goes down or recovers, AccessBay records one alert.

**Retries.** If every provider fails, AccessBay tries the whole list again after 1 minute, 5 minutes, 15 minutes, 1
hour, 3 hours, 6 hours, 12 hours and then daily. It stops after the **Email retry period** in AccessBay > Email settings, which
is 3 days by default and can be 1 to 5. The first time every provider fails, AccessBay records an alert, once per outage. When the retry
period is spent, the email is marked failed and an alert is recorded.

**A bad address.** If a provider says the address itself can't receive mail, AccessBay doesn't try other providers.
It marks the email failed and adds the address to the Blocked addresses list.

**When the outcome is unknown.** If a connection drops after the email was sent, AccessBay can't tell whether the
provider took it. Brevo and Resend accept a repeat of the same email safely, so AccessBay asks the same provider
again. For the other providers, AccessBay marks the email "Possible duplicate" and carries on with the next round,
because a duplicate email is better than a lost licence email.

**Site Health.** The "AccessBay email delivery" check warns when `wp_mail` is your only provider, a provider is
paused or failed its last test, a provider's credits ran out, a provider with a webhook has reported nothing for 7
days although it accepted email, an email failed every retry, or the primary provider or the site's own mail failed
in the last 24 hours.

## Monitoring and alerts

**What is checked.** Once an hour AccessBay checks every enabled provider. If a provider can check its login details
without sending, AccessBay does that. `wp_mail` and the providers that can't (ZeptoMail and SMTP2GO) are judged from
their real sends. The **Status** and **Last check** columns of the Email providers table show the result. The
**Monitoring and alerts** card shows when the last check ran and when the next one runs.

**Daily test send.** It is off by default, because it sends real email. To turn it on, switch on **Send a daily test
email** in AccessBay > Email settings. AccessBay then sends a short test email through each enabled provider once a day. A
provider that is paused, or has reached its sending limit at that moment, is skipped. It goes to
**Daily test email recipient**, or to the site administrator if that is empty. The Site Health check warns if a
provider refuses it.

**Who is told.** When a provider goes from working to failing, AccessBay shows a notice on its own screens and emails
the addresses in **Email problem alerts** in AccessBay > Email settings. Enter up to ten, one per line or separated by commas. If
it is empty, the email goes to the site administrator. It is sent through a provider that works, never the failing
one, or through plain `wp_mail()` if none does. While the problem lasts, AccessBay sends one reminder every 24 hours
at most. When the provider works again, it sends one more email. If every enabled provider fails, that counts as its
own problem, and it closes when one provider works again.

**The notice.** A red box at the top of the Email providers screen says "Email delivery has a problem" (or "Email
delivery has problems" when there are several) and lists each affected provider.

Addresses in error text, alerts and alert emails are masked, for example `j***@example.com`. A staging copy holds
alerts under its send guard instead of emailing them.

### When a buyer's email does not go out

A provider alert tells you a provider is failing. A single buyer's licence key email can also fail while every provider
is fine, and until now that went unseen. AccessBay now raises a **critical alert** for each of these, naming only the
order numbers:

- the email **failed** after its retries;
- its address was **refused** because it is blocked or has bounced;
- it is **held** because its recipient is not on the staging email addresses of a site that is not production;
- it has **waited in the queue for more than 30 minutes**;
- it is **held because the order is a test order** (this alert is raised at most once a day).

The daily comparison with WooCommerce checks too: a fulfilled order whose key email was not sent, was still queued,
failed or was held after two hours raises an alert with that status.

You are told by email at the site administrator's address, once an hour by default, once a day, or at once for each
alert, as you choose under **Settings > Email settings > Critical alert emails**. The email is sent through your own
providers and send guard, lists alert codes, times, counts and order numbers only (never a licence key, a customer's
name or email address), and is not sent when nothing is open. While one of these alerts is open, the health ping
answers `503`, so an uptime monitor can page you. Clearing the alert stops both. See
[Critical alerts](/guide/health-checks/#critical-alerts). Provider outages are still reported as above, not repeated
as buyer email alerts.

## What buyers see about the licence email

The licence email is the one a buyer waits for, so its state is shown to them. From the email log's statuses AccessBay shows one of five states:

| State | Email log status |
|---|---|
| On its way | Queued |
| Sent, not confirmed | Accepted, with no delivery report yet |
| Delivered | Accepted, and the provider reported delivery |
| Not delivered | Bounced, failed, suppressed, or accepted and then reported bounced or as spam |
| Not sent | Held or cancelled, for example while the shop's email is still being set up |

**Held in test mode.** The email follows the mode of its order, not the mode the store is in now. The licence email of a test order is held, and stays held after you switch to live mode, so a test order never mails a buyer; the email of a live order is sent even while AccessBay is still in test mode. On a site that is not a production site, every email is held. Held mail goes only to administrators and the test email list. Only someone who manages the store (WooCommerce or AccessBay administrator) sees a note about it on the thank-you page: it says the licence email to that address was held because the order is a test order, that WooCommerce's own order emails are separate and still go out, and that you can add the address to the test email list to send it. Switching to live mode does not release it. This is decided for each request, never from the page's cached HTML. A buyer never sees test mode: the answers the thank-you page and the portal fetch for a buyer carry neither the "held" flag nor the masked address of such an email, so the thank-you page says only where licence keys are sent and the portal says no licence email has been sent for the order. The text never contains a key. An email with no order (for example a customer portal link) follows the store's mode. If AccessBay cannot read the mode of an email's order, it holds the email instead of guessing, raises a buyer-email alert, and you can retry it from its page. A live store shows no such line; a held email with another reason keeps the generic "Not sent" line.

**When another plugin sends your email.** If a mail plugin replaces WordPress's `wp_mail()` or hooks `pre_wp_mail`, the All site email tab cannot see that email. On such a site the tab shows a notice above the table, even when older entries are listed, and points to the AccessBay email tab, where AccessBay's own emails are still listed. The notice is hidden while a search or filter is on, so a filter with no results shows the normal "no matches" message. A `pre_wp_mail` hook counts only when a function other than WordPress core's is attached to it.

The buyer sees the address with the middle of the name hidden and the whole domain kept (`j***@gmial.com`). If the email has not arrived, the buyer can ask for it again from their account, up to 3 times per order per hour. The new email goes to the same address, is recorded in the log as a resend of the first, and is checked like any other licence email: licences that have ended are left out, and with none left nothing is sent. A suppressed address is never mailed by this button and is never lifted by it; only you can lift a suppression in the log. No setting is needed, in Free or in Pro.

## Change the wording of your emails

Go to AccessBay > Emails. AccessBay Free and AccessBay Pro come with the same screen; every email either one registers
appears in the list, with no setup.

**Brand.** The top card holds what every email shares: **Store name**, **Logo address (https)**, **Accent colour
(#rrggbb)**, **Postal address** and **Support email**. Each field starts from your store's own details (WooCommerce
gives them), shown as a grey hint. Type a value to override it, then select **Save brand**. A logo that isn't an
`https` address, an accent that isn't `#rrggbb` and a support email that isn't an address are refused, so the screen
never saves something an email would silently drop.

**Wording.** Pick an email under **Email template**. Three plain-text fields change what it says:

- **Subject**, up to 150 characters, on one line.
- **Intro** and **Closing**, up to 1000 characters each, line breaks kept.

An empty field keeps the email's own wording (the subject's default is the field's grey hint). The intro is added as a paragraph after the email's first heading
and the closing as a paragraph before its footer. Under the fields, each
variable is a button: select one to insert its `{{tag}}` where the cursor is. `{{store.name}}`,
`{{store.support_email}}` and `{{store.address}}` work in every email; an email adds its own, such as an order number.
A link variable is offered in the intro and the closing but not in the subject, which is read in notifications and
logs. There is no variable for a licence key or a download link: those are written into the email only when it is sent
and can't be placed in your own wording. A tag the email doesn't have is refused when you save, and the message names
it.

Wording is plain text. HTML you type is shown as text, never run.

**Preview.** The preview updates as you type, in a frame that runs no scripts and loads nothing from outside. It
shows the subject, then the email as **HTML** or **Text**, at **Desktop** or **Phone** width. It is filled with sample
values only: it never reads an order, a customer or a key, so the links in it don't work. The preview uses your saved
brand; save the brand to see a change in it.

**Send test to me** sends the email, with sample values, to the email address of your own WordPress user, through your
providers in their order. You can't choose another address. The result says whether it was sent.

**Save wording** stores the three fields. Every save adds a new record and the previous one becomes inactive, so
nothing is overwritten; there is no history screen in 1.0. **Reset to default** asks for confirmation, then returns
that email to its own wording. Saving three empty fields does the same.

Emails already waiting to send use the wording as saved when they are sent, not when they were queued.

## The email log

Go to AccessBay > Email log. It has three tabs, **AccessBay email**, **All site email** and **Blocked addresses**.

- **AccessBay email** lists every email AccessBay sends, with its status. Open one to see its **Attempts** (each
  provider tried, the result and how long it took) and its **Delivery reports** (delivered, bounced and so on). Use
  **Retry** to send a failed or held email again, **Cancel email** to stop one that is waiting, and
  **Resend** to send a new copy. A resend is built again from current data, and the original stays in the log.
- **All site email** lists every email your site sends with `wp_mail`, from any plugin, with its recipient, subject,
  time and result.
- **Blocked addresses** lists addresses AccessBay won't send to: those that bounced or reported spam, and those added by
  hand. **Unblock** removes one.

The logs keep recipients, subjects, times and results. They don't keep the body of any email.

**What the licence key email shows beside each key.** Each key is listed with its product's name, the sites it allows
("1 site", "5 sites" or "Unlimited sites") and when it ends: "Expires" and the date in your site's date format
("Expired" when that date has passed), "Never expires" for a licence with no end, or "Valid for 365 days from first
activation" when the licence's term only starts once the buyer activates it. Terms bought or granted later on such a
licence add up ("Valid for 395 days from first activation"), and a lifetime one among them makes it "Never expires".
These come from the licence and the product, read when the email is sent, so a
later change to the sites shows in a resend. They carry no buyer details. If one licence's details can't be read, its
key is still sent, without them. The preview in the email editor shows sample details.

**Where the licence key email sends the buyer.** The preview line reads "Your licence key" for one key and "Your
licence keys" for several. The email tells the buyer to open **My Account › Licences and downloads** and has a button
**Open Licences and downloads**. A buyer who has no account on your store (a guest checkout) is told to ask for a
sign-in link on that page, which sends one to the email address on the order. When your store has no portal page set,
the email says to contact the store instead of naming a page. The email uses the same portal name as the thank-you page.

**Licence key emails after a refund.** The email with the buyer's licence keys is put together when it is sent, not when
the order is paid. Each time it goes out (the first send, an automatic retry, or a **Resend**), AccessBay checks each
licence at that moment and leaves out the key of any licence that has ended: refunded, revoked, charged back or voided.
A licence counts as ended once everything paid for it has been refunded or charged back, even if it is also
suspended. A key whose licence is suspended (a dispute is open, or you suspended it) or has expired, but is still paid
for, is still sent, because it is still the buyer's key.

- If some keys are left, the email lists only those.
- If none are left, nothing is sent. The email shows as **Failed**, and its error starts with `render_permanent`.
  AccessBay doesn't retry it.
- **Resend** on such an email is refused, with the reason "Nothing was sent: every licence in this email has been
  refunded, revoked, charged back or voided, so it has no key left to send." No new email is added to the log.

This works the same in AccessBay Free and with AccessBay Pro, and there is nothing to set up.

**Held emails.** A held email has not been tried yet. The list shows the reason under its status, for example "Held: test mode or not a live site", and the email's page has a "Why this email is held" box with what to do. When AccessBay is in test mode, a notice at the top of the AccessBay email tab says "AccessBay is in test mode": emails with no order, and emails of test orders, are held. Switching to live mode releases the first kind; a test order's email stays held.

### Filtering the logs

Each log has its own filters in one row above the table. Each filter button shows its choice, for example "Status:
Failed, Bounced". A filter that allows several values opens a menu of checkboxes that stays open while you tick, and a
row matches when it has any ticked value. **Clear filters** appears when any filter is set and puts them all back.

- **AccessBay email:** **Status** (Waiting to send, Held, Accepted, Blocked, Failed, Cancelled, Bounced), **Delivery**
  (Delayed, Delivered, Bounced, Reported as spam) and **Email provider** (one provider, or all). The table shows the recipient,
  the template (with a "Possible duplicate" badge when it applies), the status, whether the provider reported
  delivery, the email provider, the number of attempts and a **Retry** button on a failed or held email. Where a provider can't report delivery, the delivery column says
  so: "Sent. This provider doesn't report delivery." The list and an email's page refresh by themselves every 10 seconds
  while an email is still waiting to send, and again each time you come back to them.
- **All site email:** a **Search recipients** box and a **Result** filter (Sent, Failed). The table shows the recipient,
  subject, time, result and any error.

Use **Load more** under the table to see older rows. These filters are not part of the page address and you can't
save them as views, unlike the lists on other screens ([Search and filters](/guide/finding-things/)).

### Site-change request emails

Two emails go with [site-change requests](/guide/activations/#site-change-requests), in AccessBay Free and with
AccessBay Pro, with nothing to set up:

- **A site-change request is waiting** goes to the addresses in **Email problem alerts** (the site administrator's
  address when none is set) when a customer files a request. It names the new site, the site to replace and the customer's reason, with a link to
  AccessBay.
- **Your site-change request** goes to the customer when you approve or decline the request. It says which, names the
  site and includes your note, with a link to the customer portal.

Both are transactional, so they go out even to a buyer who stopped other emails. Their stored subjects never name a
site; the queued email keeps only the request's ID, and the message is written when it is sent, so a request erased in
between sends nothing.

### Licence security notice

**A security notice about your licence** goes to the licence's owner when the licence is
[flagged](/guide/licences/#abuse-flag) because it was refused on several different sites. It comes with AccessBay Free
and with AccessBay Pro, with nothing to set up, and goes out at most once per licence every 7 days, even if the licence
is flagged again in between.

The email accuses no one and names no site or domain: it gives the last four characters of the licence key, says the
attempts were refused and that nothing about the licence has changed, suggests keeping the key private and links to
the customer portal, where the buyer sees the sites the licence is active on. It is transactional, so it goes out even
to a buyer who stopped other emails. It is listed under [Change the wording of your
emails](#change-the-wording-of-your-emails) like every other email. The queued email keeps only the licence's ID.

### What each AccessBay email records

Each email AccessBay queues also records what it is about, so it can be found by order and by customer:

- **Order:** the order the email is about, for the licence key email and its resends.
- **Customer:** the customer record it is for, for the licence key email, the portal sign-in link, the account claim
  link and the claim notice.
- **Subject:** the template's fixed subject line, at most 150 characters, set when the email is queued. It never holds
  the buyer's name, address, order number or a licence key: those appear only in the message, which is written at send
  time and never stored. The licence key email records "Your licence keys", even when it went out as "Your licence key"
  for a single key.
- **Template version** and **language:** the version of the email's template and the site language it is written in.

An email queued before the update that added these records gets its order and customer filled in during the update, where
they can be worked out from what the email already stored (the licence key email's order, the customer of a portal or
claim email). Its subject, template version and language stay empty. The update works through the log in batches, can
be run again safely and never links an erased email back to a customer.

The admin REST routes `POST /accessbay/v1/admin/outbox/list` and `POST /accessbay/v1/admin/outbox/{id}/detail` return
the new fields as `order_id`, `customer_id`, `subject`, `template_version` and `locale`, each `null` where it was not
recorded. This works the same in AccessBay Free and with AccessBay Pro, and there is nothing to set up.

### Retention

AccessBay keeps all of it by default. In AccessBay > Email settings, **Email history** is 0, which means keep
everything. Enter a number of days to delete older AccessBay emails, their attempts, delivery reports and site-mail
log entries. An email still waiting to be sent is never deleted.

### Privacy export and erase

AccessBay adds a person's emails to the WordPress personal data exporter and eraser under Tools. The export covers
the mail log entries, attempts, delivery reports, site-mail log entries and blocked addresses for the person's address.
An AccessBay email counts as the person's when it carries their customer record or is about one of their orders, so a
delivery email sent to an order's billing address is found too. An email sent to their address counts too, unless it
is about another person's order: a resend of someone else's order to a corrected address that happens to be this
person's stays out of their export and erase, and belongs to the order's own buyer.
For each AccessBay email the export lists the template, subject, status, stored details, dates and the address masked to its first
character (`a***@example.com`).
The eraser deletes emails that were never sent and replaces the address in the rest with a placeholder. It also
removes their subject and their link to the customer record, and the duplicate-send key of sign-in and account-claim
emails, which names the customer record. It keeps ids, status, timing, the order the email was
about, the template version and the language, because the order itself is kept as a tax record. The emails eraser
runs before the orders and customer record erasers, which replace the email it finds them by. A blocked address stays blocked. The privacy policy text
AccessBay suggests in WordPress's policy guide (Settings > Privacy) names these records.

## What buyers can stop, and what they always get

Every AccessBay email has a category. Buyers can stop two of them; the third always arrives.

- **Always sent (transactional):** the licence key email, portal sign-in links and claim notices. These never carry a
  stop link, and a stop link never blocks them. The first-release email, the site-change emails and the licence security notice are in this category too.
- **Can be stopped (service and marketing):** emails such as update notices and offers. AccessBay makes a stop link
  for each one, for the address it was sent to, for the email's text to show. AccessBay also prepares a `List-Unsubscribe` header with one-click unsubscribe
  (RFC 8058) for these emails; in 1.0 the email providers don't pass that header on yet, so mail apps show no
  unsubscribe button of their own.

The stop link opens a page on your site that asks the buyer to confirm and changes nothing until they do. Confirming
stops service and marketing email to that address; the licence key, sign-in links and receipts still arrive. A
one-click `POST` to the link (no login, no cookie) confirms in the same way, without the page. The link carries no readable address: it is
sealed with your site's key, so it can't be changed to stop someone else's email. A link stops working a year after
its email was sent, and the page then answers exactly as it does for a working link, so the page can't be used to test
links or addresses. The page is rate limited.

A confirmed stop is kept as a blocked address with the reason **unsubscribe**, and a service or marketing email held
back by it shows as **suppressed** in the email log. Resending that email from the log can lift the block first.
Stops are part of the privacy export, and the eraser replaces the address while the stop stays in force.

This works the same in AccessBay Free and with AccessBay Pro, and there is nothing to set up. The stop link is sealed
with your site's AccessBay key; when the key can't be read, a service or marketing email is retried later instead of
going out without its stop link, and fails with an alert if the key stays missing.
