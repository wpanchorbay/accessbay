---
title: "Privacy and erasing customer data"
description: "What AccessBay exports and erases through WordPress's privacy tools, what it keeps for tax and licence records, and wording for your privacy policy."
---
AccessBay connects to the WordPress privacy tools under Tools > Export Personal Data and Tools > Erase Personal Data.
WordPress looks a person up by the email address in the request. AccessBay then exports or erases its own records for
that person. Install statistics have their own section: see
[Install statistics](/guide/install-statistics/#export-and-erase-personal-data).

## What stays when you erase a customer

Orders are tax records, so erasing never deletes them. A licence stays too, so a live licence keeps working.

- **WooCommerce orders.** WooCommerce keeps the billing address and VAT details on an order by default, for your tax
  records. AccessBay does not change this. What WooCommerce removes is set under WooCommerce > Settings > Accounts &
  privacy.
- **AccessBay's copy of an order.** The email becomes a placeholder, and the IP address and attribution are cleared.
  The amounts, dates, tax snapshot and tax evidence stay. AccessBay Free stores no billing details on an order. If
  WooCommerce or an add-on stored a billing address there, the setting **What an erasure request does to order
  billing details** decides whether it is kept or erased. See
  [Plugin settings](/guide/plugin-settings/#what-an-erasure-request-does-to-order-billing-details).
- **Licences.** A licence stays. An activation that is still active keeps its site address, because that address is how
  the licence is checked.

## What AccessBay erases

- **The customer record.** The email is replaced with a placeholder. The name, company, VAT number, country and the link
  to a WordPress user are cleared. Saved addresses, customer portal sign-in links and portal sessions are deleted.
- **Deactivated activations.** The site address is replaced.
- **Emails.** An email is the person's when it went to their address, carries their customer record or is about one of
  their orders. Emails that were never sent (queued or held) are deleted. The rest keep their id, status, timing, the
  order they were about, the template version and the language; the address, the subject and the link to the customer
  record are removed. An address that was suppressed stays suppressed.

## What the activity logs hold for a person

The request log, the download log, the licence timeline and the audit log hold full IP addresses and browser
identification (user agent). AccessBay keeps them for security, abuse handling, checking that a licence is not shared
beyond the sites it allows, and proof that a download happened. Only administrators with the activity-log capability
can read them.

AccessBay finds a person's rows through their customer record, their licences and, for the audit log and the
timeline, the WordPress user with that email address. It never searches by IP address alone: an IP address is not an
identity, and many people can share one.

- **Export.** Tools > Export Personal Data adds four groups: AccessBay request log, AccessBay downloads, AccessBay
  licence timeline and AccessBay audit log. Each row shows its time (UTC), what happened, and the full IP address and
  browser identification where AccessBay stored them. Large exports are paged, 50 rows a page.
- **Erase.** Tools > Erase Personal Data anonymises the rows and keeps them. Request, download and timeline rows lose
  the IP address, the browser identification and the customer id, so counts stay right. Audit rows keep the action and
  the time and lose the person who did it, the IP address and the browser identification. WordPress shows a message
  saying what was kept and why.
- **Saved list views.** Admins can save list searches with a name. Tools > Export Personal Data adds a group called
  AccessBay saved list views for views whose search or name holds the email, with the list, name and search of each.
  Tools > Erase Personal Data removes the searches and names that hold the email. A view saved by name only can't be
  matched to a person and stays until the view is deleted.
- **Run order.** The log eraser runs before the customer record eraser, because the rows are found through the
  customer record's email.

## How long AccessBay keeps its logs

AccessBay keeps the full IP address of a visitor in the request log and the download log, so you can see who did what.
You decide how long each log is kept under Settings: the request log (default 90 days), the download log (90 days),
the audit log (365 days) and the licence timeline (365 days). The download log, the audit log and the licence timeline
are pruned once a day. The request log prunes itself as requests arrive, and it also keeps at most the number of rows
in the **Request log size** setting (100,000 by default), removing the oldest first. A value of 0 keeps a log for ever,
and the highest value is 3650 days. Request log rows written before AccessBay 1.0.0 keep the shortened address they were
saved with. Install statistics never store an IP address, and the install export has none. See
[Plugin settings](/guide/plugin-settings/#all-settings) for the settings.

## Your privacy policy

Say that you keep order details for tax records, even after a person asks you to erase their data. If your
setting keeps billing details on orders, say that too. Suggested wording:

> When you ask us to erase your data, we remove it except what the law requires us to keep. We keep order records,
> including your billing address and VAT details, for our tax records.

AccessBay adds suggested text to Settings > Privacy > Policy Guide that says full IP addresses and browser
identification are stored in the request, download and audit logs, why, who can read them, the default retention
periods (90 days for requests and downloads, 365 days for the audit log and licence timeline) and that you can change
them. Check that the periods match your settings before you publish it.

Check the wording against the rules that apply to your business.
