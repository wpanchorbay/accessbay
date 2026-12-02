---
title: "Plugin settings"
description: "How the Settings screen works, what every setting does, how to show AccessBay in the admin bar, and how to erase all AccessBay data."
---
## The Settings screen

Go to AccessBay > Settings. The screen has sections: **General**, **Email settings**, **Network**, **Logging**,
**Licensing**, **Installs** and **Plugin**. Email providers has its own entry in the sidebar. To jump straight to a
setting, [search for it](/guide/finding-things/#settings-in-the-results).

- A setting that is on or off is a full-width row: its name and help text on the left and a switch on the right.
  Select anywhere on the row to flip it.
- Nothing changes until you select **Save changes**. AccessBay then shows "Settings saved".
- If you leave the screen with unsaved changes, AccessBay asks "Leave without saving?".

## All settings

| Section | Setting | What it does |
|---|---|---|
| General | Mode | Test marks new orders and licences as test ones, so they stay apart from real ones. Live is for real customers. Switching from live to test while live sites are activated asks you to confirm first: in test mode the licence server does not recognise live sites, so they stop validating until you switch back. Switching either way also asks what to do with WooCommerce products you connected by hand in this mode but not in the other: **Copy** adds their connections to the other mode. Nothing already there is changed, and the copy is recorded in the activity log. Each connection must pass the same checks as one you make by hand (for example it cannot be downloadable, and its price must be on sale). If any fails, nothing is copied or switched, and the dialog names each product and the reason, so you can fix it or choose Skip. A variation keeps its own price in the copy, even when its product sells a different one. Products deleted from WooCommerce are left out. **Skip** copies nothing: a product with no connection in the other mode gets no licence key there, and a variation with none of its own is sold at its product's price if its product is connected there (except a product managed from AccessBay, where the variation gets no licence key). Orders AccessBay has already recorded keep their mode and price. An order placed or paid before the copy that AccessBay has not processed yet gets an alert and no licence key, even if it is paid later, so pause sales and let pending orders finish first. Without WooCommerce active, leftover connections never block the switch. **Cancel** changes nothing. |
| General | New order origin | Where new orders start. In this release orders come from WooCommerce, so leave it on WooCommerce. Only WooCommerce is offered: there is no checkout built into AccessBay yet, and a later release adds the other choices. See [Known limits](/guide/known-limits/). |
| General | Use AccessBay pricing styles | On by default. On: the [pricing table](/guide/pricing-table/) wears AccessBay's light look, built from your theme's text colour and font. Off: only the layout is added, so your theme and your own CSS style it. A filter in code overrides this. See [Match your theme](/guide/match-your-theme/). |
| General | Send licence keys for orders paid offline | When a bank transfer or cheque order counts as paid. **When the order is Completed** (the default) sends the key only at Completed (an order that also has a product needing processing, such as a physical one, sends it at Processing under either choice). **When a staff member marks it Processing or Completed** also sends it when a staff member who can edit shop orders moves the order to Processing. Cash on delivery always waits for Completed, an order's own buyer never confirms it, and an order already in Processing needs Completed. In the REST API the setting is `woo_offline_paid_status`, with the values `completed` and `processing`. See [Orders paid offline](/guide/woocommerce/#orders-paid-offline). |
| General | Archived products | Keep updates: customers with a valid licence keep downloads and updates after you archive a product, until their licence expires. Stop updates: archiving ends downloads and updates for everyone. Archiving always ends new sales. |
| General | Event retention | How many days AccessBay keeps finished background events before deleting them (1 to 3650). Licences, orders and their history are not affected. |
| General | Delay warning | Minutes a background task may wait to run before the background-tasks check warns (1 to 59). See [Health checks](/guide/health-checks/). |
| General | Customer portal page | The page where customers see their licences and downloads. You choose it from a list of your pages. Choose None to turn the portal page off. |
| General | Support email | The address customers see on the thank-you page and in the customer portal when they need help. Empty shows none. |
| Email settings | Email history | Days to keep a record of each email AccessBay sends, with its delivery results and the site email log. 0 keeps everything (0 to 3650). |
| Email settings | Email retry period | Days a failed email keeps being retried before it is given up (1 to 5). |
| Email settings | Staging email addresses | On a staging site, email is sent only to these addresses and to administrators. Enter one address per line, or separate them with commas. |
| Email settings | Email buyers about new releases | On by default. Whether publishing a stable release emails your buyers. Off, a release published in the meantime is never emailed later. See [Emailing buyers about a release](/guide/products/#emailing-buyers-about-a-release). |
| Email settings | Send a daily test email | Once a day, send a short test email through each email provider. Off by default. |
| Email settings | Daily test email recipient | Where the daily test email goes. Empty uses the site administrator address. |
| Email settings | Email problem alerts | Who is emailed when an email provider stops working and again when it recovers, up to ten addresses, one per line or separated by commas. Empty uses the site administrator address. |
| Email settings | Critical alert emails | How often the site administrator is emailed about problems that can leave a paying customer without a licence key: **Hourly** (the default) or **Daily** sends one summary of the new problems, **Immediately** sends one email per problem. Nothing is sent when there are none. Open alerts also show on the Health screen and in a banner on every AccessBay screen; see [Health checks](/guide/health-checks/#critical-alerts). |
| Network | Trusted proxies | Servers that pass visitors' requests on to your site, such as a load balancer. One IP address or range (CIDR) per line; commas also work. AccessBay believes the visitor address they report. |
| Network | Behind Cloudflare | Turn on if your site is served through Cloudflare, so AccessBay sees each visitor's real address. |
| Logging | Request log retention | Days to keep the record of requests to your site, with each visitor's full IP address (0 to 3650, default 90). 0 keeps everything. |
| Logging | Download log retention | Days to keep the record of package downloads, with the full IP address (0 to 3650, default 90). 0 keeps everything. |
| Logging | Audit log retention | Days to keep the record of who changed what in your store (0 to 3650, default 365). 0 keeps everything. |
| Logging | Licence timeline retention | Days to keep each licence's timeline of events (0 to 3650, default 365). 0 keeps everything. |
| Logging | Imported legacy log retention | Days to keep the log lines and activation IP addresses copied from your old licence system by an import (0 to 3650, default 365). 0 means imported logs are never pruned. |
| Logging | Request log size | The most requests the log keeps, the oldest removed first (1000 to 1,000,000, default 100,000). |
| Licensing | Longest access period | The furthest ahead you can set the date a customer's access ends, in days (1 to 365). |
| Licensing | Licence key prefix | The letters every new licence key starts with. |
| Licensing | Free staging sites | How many staging sites a licence can keep active without counting toward its site limit. 0 turns this off (0 to 1000). |
| Licensing | Site change mode | How often a licence may move to a new site: self-service (the default; customers move it themselves, within the allowance below) or request only (once a licence's sites are used, every new site is refused until you reset the licence). A product can choose its own mode: open the product's **Sites** tab and use **Site change mode** (it follows this setting until you choose one). Staging sites, the same site again and sites you deactivated never count; unlimited licences are never limited. See [How often a licence can move to a new site](/guide/activations/#how-often-a-licence-can-move-to-a-new-site). |
| Licensing | Site change allowance | In self-service, how many new sites a licence may take beyond its site limit within the window below (0 to 100, default 1). With 0, a licence whose sites are used takes a new site only once the window has passed or you reset it. |
| Licensing | Site change window | In self-service, the number of days the site change allowance counts over (1 to 365, default 30). |
| Licensing | Refused sites before a licence is flagged | A licence is flagged for review when more different sites than this were refused activation within the flag window (1 to 100, default 2). The flag only tells you; it never suspends the licence. See [Abuse flag](/guide/licences/#abuse-flag). |
| Licensing | Flag window | The number of hours the refused sites count over (1 to 720, default 24). |
| Installs | Collect install statistics | On by default. Count the anonymous daily pings that plugins built with the SDK send to your store. Turned off, pings are answered and dropped. See [Install statistics](/guide/install-statistics/). |
| Installs | Active install window | An install counts as active while its last ping is at most this many days old (1 to 90). |
| Installs | Install statistics retention | Days after which an install that stopped pinging is deleted, with any address and email it shared (30 to 730). |
| Plugin | Delete data when the plugin is deleted | See below. |
| Plugin | What an erasure request does to order billing details | Follow the WooCommerce setting (the default), keep the billing address and VAT number, or erase them. See below. |
| Plugin | AccessBay in the admin bar | See below. |
| Plugin | Share this site's address and admin email with WPAnchorBay | Off by default. See [Self-update of AccessBay](/guide/self-update/). |

Settings that offer a choice show readable labels, not raw values.

The [email setup](/guide/email/) page explains the email settings in context, and
[Health checks](/guide/health-checks/) explains Delay warning.

## How log retention affects replacing a file

Before AccessBay lets you replace the file of a published release without force, it looks for signs that the version was used. Two of the places it looks are pruned by the **Download log retention** and **Licence timeline retention** settings. If either is shorter than the age of the version (and not 0), older downloads may already be gone from those logs. The check then shows a note saying so. It does not block the replace by itself, but it means "no use was recorded" says less. Keep the logs longer, or set them to 0, if you want that answer to cover more. See [Replace the file of a release](/guide/products/#replace-the-file-of-a-release).

## The Plugin section

The Plugin section holds the settings about the plugin itself rather than your store. Its on-or-off settings are off
until you turn them on. The erasure setting is a choice and starts as Follow the WooCommerce setting.

## AccessBay in the admin bar

Turn this on to add an AccessBay link, with the AccessBay icon, to the bar at the top of the WordPress admin. It opens
the AccessBay home.

- After you select **Save changes**, the link appears or disappears at once. You don't need to reload the page.
- It shows only in the admin, never on your site's pages.
- It shows only to people who may open AccessBay.
- The icon takes its colours from the admin colour scheme the person chose in their WordPress profile, including the
  hover colour, and it follows a browser's forced-colours mode.

## Delete data when the plugin is deleted

When you delete AccessBay from the Plugins screen, it always stops its background tasks and removes its temporary data.
Your products, licences, orders and customers stay, so you can install AccessBay again and carry on.

Turn this setting on if you want deleting the plugin to remove everything instead: AccessBay's database tables, its
settings, its products, its licence and API keys, its secret key file and its stored files. This cannot be undone, so
make a backup first. Only site administrators see this setting. On a multisite network only super admins see it, and
it applies to one site at a time. The folder of stored files stays while another site on the network uses the same
folder.

You can also opt in for every site at once by setting `ACCESSBAY_REMOVE_ALL_DATA` to `true` in your site's
configuration file.

## What an erasure request does to order billing details

When someone asks for their personal data to be erased (Tools > Erase Personal Data), AccessBay always replaces the
email, IP address and attribution on their orders and keeps the orders themselves for your tax records. The customer
record always loses its name, email, company, VAT number and addresses. This setting decides only about the billing
address an order may hold, which is where the VAT number and the billed name and company are kept. AccessBay Free
stores no billing details on its own orders. WooCommerce or an add-on may.

- **Follow the WooCommerce setting.** The default. The details are erased if WooCommerce > Settings > Accounts &
  privacy > "Remove personal data from orders on request" is on. They are kept if it is off or WooCommerce is not
  active.
- **Keep the billing address and VAT number.** The details stay as tax records.
- **Erase the billing address and VAT number.** The details are cleared.

WooCommerce's own orders always follow the WooCommerce setting, whatever you choose here. See
[Privacy and erasing customer data](/guide/privacy/).

## Erase all data

Erase all data removes the same things as deleting the plugin with the setting above turned on, but keeps AccessBay
installed and active. AccessBay then sets itself up again, as on a fresh install: it creates its tables again, gives
the default roles their capabilities back and runs its health checks again. Use it to start over, for example after
testing on a staging site.

- Only a site administrator can do it. On a multisite network only a super admin can.
- You type `ERASE` to confirm and enter your own WordPress password. A wrong password erases nothing, and the audit log
  records the attempt (never the password). After five tries in 15 minutes you wait before you can try again.
- If AccessBay made a secret key file for your site, it makes a new one. Download its new recovery key afterwards
  ([The secret key](/guide/secret-key/)). A secret you set in your site's configuration file stays as it is.
- AccessBay goes back to test mode and its default settings.
- If AccessBay Pro is active, its data (saved payment methods) is erased too.
- On a multisite network only the current site is erased. The folder of stored files stays when another site on the
  network uses the same folder, and the audit log says so.
- The erase is recorded in AccessBay's audit log, with who did it and when.

If something stops the erase partway, AccessBay says so and records it in the audit log when it can. Run it again to finish; running it twice does no harm.
