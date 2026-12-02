---
title: "Troubleshooting"
description: "Fixes for the problems people meet most often with updates and with licence activation from an SDK plugin."
---
## An update is not offered for a plugin with an Update URI

**What you see.** A plugin that updates from its own server, such as AccessBay or a plugin a vendor sells through
AccessBay, shows no "update available" notice, though a newer version exists. Nothing is wrong with the plugin or its
licence.

**Why.** Such a plugin has an `Update URI` header. WordPress asks api.wordpress.org about all your plugins first. Only
if that request succeeds does it go on to ask each plugin's own update source. When api.wordpress.org can't be reached,
WordPress stops there and skips the updates for every plugin that has an `Update URI` header (in
`wp-includes/update.php`, `wp_update_plugins()` returns after the failed request, before it reaches the per-plugin
step). The plugin's own server is never asked.

**What to do.**

1. Check that your server can reach `https://api.wordpress.org`. A firewall, a missing DNS resolver, a blocked outgoing
   port 443, or `WP_HTTP_BLOCK_EXTERNAL` set to `true` without `api.wordpress.org` in `WP_ACCESSIBLE_HOSTS` are the
   usual causes.
2. Run `wp cron event run wp_update_plugins`, or open Dashboard > Updates and select **Check again**.
3. If your host blocks outgoing requests on purpose, allow `api.wordpress.org` as well as the plugin's update host.

Until it is reachable you can still update by uploading the new zip in Plugins > Add New > Upload Plugin.

**If it is your own product** that customers don't see updates for, and your server can reach api.wordpress.org, check
that a cache or page optimiser is not damaging the release information. Run `wp accessbay health` on the site that sells
the product and see [Server caches and optimisers](/guide/requirements/#server-caches-and-optimisers).

## Activation fails with `abs_mode_mismatch`

**What you see.** A plugin built with the SDK refuses a licence key you know is valid. The message says it is a test
licence and that this build accepts live licences only (or the reverse).

**Why.** A store in test mode issues test licences. An SDK client built for live use refuses an answer for a test
licence, and a client built for test refuses a live one. This is on purpose: the two never mix.

**What to do.** Build the plugin you are testing with `'mode' => 'test'` in the SDK config when it talks to a store in
test mode, and keep `'mode' => 'live'` (the default) for the release you ship. See
[the SDK page](/developers/sdk/#test-mode-and-live-mode). If you are a customer, enter your live key.

## Replace file says the public files are not up to date

**What you see.** After you replaced the file of a release, the dialog says the file is replaced but the public update files are still being updated, with **Finish update** or **Retry**. From the command line, the command prints `Refused: accessbay_release_replace_meta_pending.` followed by a plain sentence. It has no HTTP status; the 503 belongs to the REST API only.

**Why.** The new file is stored and signed, but the step that writes the public update files for the version stopped, for example because the server went away or the check of those files failed. Until that is done, the update files still describe the old file, so a site that checks sees a hash that does not match and keeps what it has.

**What to do.** Select **Finish update** and send the same zip again. AccessBay sees that the file is already the stored one, changes nothing else and writes the files. From the command line, run the same `wp accessbay releases replace` command with the same zip, or run `wp accessbay releases repoint <product-id>`. Then run `wp accessbay health` and check that **File storage** and **Release signing** are good. See [Replace the file of a release](/guide/products/#replace-the-file-of-a-release).

## An order in Processing sent no licence key

**What you see.** A WooCommerce order is in Processing, and its notes say "No licence key sent: no payment recorded. Mark the order Completed when it is paid."

**Why.** WooCommerce has no paid date for the order, so AccessBay does not treat it as paid. This is common with bank transfer, cheque and cash on delivery.

**What to do.** When the money has arrived, set the order to **Completed**. WooCommerce then records the payment and AccessBay sends the key.

If your staff confirm bank transfers by moving the order to Processing, you can change **Settings > General > Send licence keys for orders paid offline** so that this move sends the key. Cash on delivery always waits for Completed, and so does an order whose buyer is the staff member who moves it. See [Orders paid offline](/guide/woocommerce/#orders-paid-offline).

## A product added to a paid order has no licence key

**What you see.** You added a product to an order that was already paid, or raised a quantity, and AccessBay shows an alert about it.

**Why.** AccessBay makes keys for what was on the order when it recorded the order. It makes none for what is added later. Refunds and disputes for the original products still work.

**What to do.** If the buyer should get a key for the addition, issue one by hand.

## An import from an older licence system was refused

**What you see.** `wp accessbay bridge import` stops with "The store is in test mode, so nothing was imported."

**Why.** Old licences are imported in live mode only. A test-mode run is refused before anything is read or changed.

**What to do.** Switch the store to live mode and run the import again. A dry run (`--dry-run`) works in both modes. See [Import from an older licence system](/guide/wp-cli/#import-from-an-older-licence-system).

## Find out who changed something

**What you see.** A licence, order, product or setting changed, and you want to know who changed it, when, and how.

**What to do.** AccessBay records each change in its audit log, in AccessBay Free and Pro alike. Open **AccessBay > Activity**
and choose the **Audit** tab. Only people with the `accessbay_view_activity` capability see it (administrators by
default). If you prefer the command line, read it with WP-CLI. Replace `wp_` with your table prefix, and `license` and
`42` with the kind of record and its id:

```sh
wp db query "SELECT created_at, actor_user_id, action, channel FROM wp_accessbay_audit WHERE subject_type = 'license' AND subject_id = '42' ORDER BY created_at DESC LIMIT 20"
```

`actor_user_id` is the WordPress user who made the change, or `NULL` when AccessBay did it on its own. `channel` says
how the change arrived: `cli` for a WP-CLI command, `system` for background work (a scheduled job, a WP-Cron run, or the queue pass that runs at the end of a web
request), and `rest` for everything else, such as an admin screen or a checkout. To list only the changes made from WP-CLI, filter on `channel = 'cli'`. Column
details are on [REST conventions](/developers/rest-conventions/#audit-trail).
