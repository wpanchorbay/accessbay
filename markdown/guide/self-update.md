---
title: "Self-update of AccessBay"
description: "How AccessBay updates itself from the AccessBay update server, what it sends, and how to turn the updates or the daily count off."
---
The copy of AccessBay you download from the [AccessBay page](https://wpanchorbay.com/plugins/accessbay/) is offered new
versions in wp-admin, the same way any plugin is. AccessBay is not listed on WordPress.org, so it asks the AccessBay
update server on wpanchorbay.com instead.

## How an update reaches you

1. WordPress runs its own update check twice a day, and when someone opens the Plugins screen. AccessBay takes part in
   it by reading one small file, `https://wpanchorbay.com/meta/accessbay/latest.json`, which describes the newest
   stable release. It sends no key and no site address.
2. If the release is newer than yours, the Plugins screen shows the usual "update available" notice. Nothing is
   installed until you choose to update. AccessBay never turns on automatic updates for you.
3. When you update, AccessBay asks the update server for a one-use download address, downloads the package, and checks
   it before WordPress unpacks it. The check uses a signature, a size and a SHA-256 hash. AccessBay carries the
   server's public key inside the plugin. A package that fails any check is thrown away.

AccessBay doesn't need a licence key to update. It is a free product (see [Free products](/guide/free-products/)).

AccessBay has an `Update URI` header that points to wpanchorbay.com. WordPress reads it as a promise that this plugin
is updated from somewhere else, so it never offers you another plugin from WordPress.org under the same name.

Before you update, take a backup of your database, and keep the zip of the version you are replacing. See
[Known limits](/guide/known-limits/#updating-from-one-release-to-the-next).

If you can't see an update, see [Troubleshooting](/guide/troubleshooting/#an-update-is-not-offered-for-a-plugin-with-an-update-uri).

## The daily count

AccessBay also sends the update server one anonymous count a day. It holds:

- the AccessBay version, the WordPress version and the PHP version,
- the environment type (production, staging, development or local),
- whether the site is a multisite network,
- the update channel (stable unless you chose beta),
- a random install id that AccessBay made for this site.

It holds no site address, no email address, no user name and no list of your other plugins. The server stores no IP
address with it. Its request log keeps only the network of your address. [Install statistics](/guide/install-statistics/) describes what the server stores and for how long.
[Network calls](/developers/network-calls/#accessbays-own-calls-to-the-update-server) lists every field.

### Share your address and email (optional)

Under AccessBay > Settings > Plugin, **Share this site's address and admin email with WPAnchorBay** is unticked by
default. Tick it if you want WPAnchorBay to be able to reach you about the version you run. The count then also carries
your site address and admin email. Untick it and AccessBay sends one new count at once that asks the server to clear
them. Only administrators can change it. On a multisite network, only a super admin can.

## Turn updates or the count off

Add one of these lines to `wp-config.php`.

To stop only the daily count, and keep the updates:

```php
define( 'ACCESSBAY_SDK_NO_STATS', true );
```

This turns the count off for every plugin on the site that uses the AccessBay SDK.

To stop the updates and the count both:

```php
define( 'ACCESSBAY_DISABLE_SELF_UPDATE', true );
```

Updates and the count are also off when the plugin's folder contains a `.git` folder, which is what a checkout from
source has. If your site sets `DISALLOW_FILE_MODS`, WordPress itself blocks installing updates.

## When you delete AccessBay

Deleting AccessBay always runs the update client's cleanup, whatever you chose under **Delete data when the plugin is
deleted**. It removes the install id, the update cache and the opt-in from your site. If you had ticked the box to share
your address, it first asks the update server to delete the record it holds for your site.

The setting for deleting your own data is separate. See [Plugin settings](/guide/plugin-settings/).
