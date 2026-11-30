---
title: "Installation"
description: "Install and activate AccessBay, what activation sets up, and what deactivating or deleting it removes."
---
Download the AccessBay zip file from the [AccessBay page on wpanchorbay.com](https://wpanchorbay.com/plugins/accessbay/). AccessBay is not on WordPress.org, so install the zip like any other WordPress plugin.

## Install and activate

1. Check the [requirements](/guide/requirements/).
2. In wp-admin, go to **Plugins → Add New Plugin → Upload Plugin**, choose the zip file and select **Install Now**.
   Or copy the `accessbay` folder into `wp-content/plugins/` on the server.
3. Select **Activate**.

<!-- screenshot: the Plugins screen with AccessBay active and the AccessBay menu in the wp-admin sidebar -->

If the server is missing something AccessBay needs, activation stops with a page that lists each problem in plain
words, such as "AccessBay needs the PHP openssl extension". Nothing has been written to the database at that point:
fix the problem and activate again.

## What activation sets up

- AccessBay's database tables (their names start with your table prefix and `accessbay_`).
- Its capabilities. Administrators get all of them. Shop managers (a WooCommerce role) get the ones to manage
  AccessBay, manage orders and view reports, but not refunds, revealing licence keys, publishing releases or changing
  settings. If you remove a capability from a role, AccessBay does not add it back.
- The **AccessBay** menu in wp-admin, for users who can manage AccessBay.
- Two links on AccessBay's row of the Plugins screen, for users who can open AccessBay: **Manage**, before Deactivate,
  opens AccessBay, and **Support**, after the other links, opens wpanchorbay.com/support in a new tab.
- Every health check, due to run straight away ([Health checks](/guide/health-checks/)).

Next, set [the secret key](/guide/secret-key/).

## The customer portal page

Buyers download their files and manage their licence keys on a **customer portal page**: a normal WordPress page that
holds the AccessBay **Customer portal** block (or the `[accessbay_portal]` shortcode). The page is what the thank-you
page, the My Account menu item, the key email and the sign-in link emails link to. Without it none of those links
appear, and a buyer has no way in.

- **Created for you.** The first time an administrator opens wp-admin after AccessBay is activated or updated, it adds
  a published page titled **Customer portal** with the block, and chooses it in **Settings → General → Customer portal
  page**. If a page already holds the block or the shortcode, AccessBay chooses that one instead; it never makes a
  second page. If you already chose a page, it leaves it alone.
- **Your choice wins.** AccessBay creates the page once. If you delete or trash it, or clear the setting, it does not
  make another. Choose a page again under **Settings → General**, or restore the one you deleted.
- **Health warning.** The **AccessBay customer portal page** test in **Tools → Site Health** warns when no page is
  chosen, when the page was deleted, is not published, or no longer holds the portal block or shortcode.
- **How buyers get in.** The key email includes a link to the portal. There a buyer asks for a sign-in link by email.
  The link works once and expires after 30 minutes. It opens a session that can view licence keys, download files and
  deactivate sites. A buyer who is logged in to WordPress, and whose customer record is linked to that account, skips
  the email: they open the portal from **My Account → Licences and downloads**.
- **When the session ends.** A session opened from a WordPress login ends with that login: logging out, changing the
  password, or logging out everywhere.
- **What buyers see.** Each licence card names its product. The **Sites** list shows only live sites, so a site that
  was deactivated no longer appears.
- **A product with no published version.** If a buyer's licence is for a product that has no published version yet,
  the Downloads tab says the licence is active and no version has been published. It tells the buyer to check back
  there, because new versions appear on that page, and shows your support email if you set one. If a download is
  asked for anyway, the portal says that version is not available, and a direct download link answers "No version of
  this product has been published yet."
- **WooCommerce My Account.** With WooCommerce and a portal page set, the My Account menu gets an AccessBay item that
  opens the portal.
  AccessBay hides WooCommerce's own **Downloads** tab for a customer who has no WooCommerce downloads, so there is no
  empty duplicate. If AccessBay can't tell, the tab stays.

A sign-in link email, or a "Link your orders to your account" email, can only be sent while a portal page is chosen. If one is attempted without it,
the email is marked failed once, with an alert in the [health results](/guide/health-checks/) naming the cause, and is
not retried.

## Deactivating and deleting

Deactivating AccessBay stops its scheduled background tasks and keeps everything else.

Deleting it always removes its scheduled actions and temporary data, and runs the update client's cleanup. If you had
ticked the box to share your address, that cleanup first asks the update server to forget your site. See
[When you delete AccessBay](/guide/self-update/#when-you-delete-accessbay). Your tables, settings, licences, orders,
customers and user capabilities stay in the database, so a store's records don't vanish because someone clicked
**Delete**.

To remove all AccessBay data when you delete the plugin, opt in first, in any of three ways:

- Tick **Delete data when the plugin is deleted** under **AccessBay > Settings > Plugin**.
- Add `define( 'ACCESSBAY_REMOVE_ALL_DATA', true );` to `wp-config.php`.
- Set the option `accessbay_remove_data_on_uninstall` to true, for example with
  `wp option update accessbay_remove_data_on_uninstall 1`. On a multisite network the option is read for each site.

With the opt-in, deleting AccessBay drops its tables, deletes its `accessbay_*` options, its products and its user
settings, and removes its capabilities from every role. It also deletes the secret key file and the folder of stored
release files. That folder stays while another site on the network may share it. On a multisite network, user settings
and the folder named by `ACCESSBAY_STORAGE_DIR` go only when every site opted in. Other plugins' tables and options are
never touched. This can't be undone, so take a backup first.

WooCommerce products that AccessBay manages are not deleted either way. See
[If you deactivate or delete AccessBay](/guide/woocommerce/#if-you-deactivate-or-delete-accessbay).
