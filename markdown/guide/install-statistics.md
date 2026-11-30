---
title: "Install statistics"
description: "What your store collects when plugins built with the SDK send their daily count, who can opt in to share contact details, how long it keeps them, and how to export or erase them."
---
This page is for the seller: the person who runs the AccessBay store. If you sell or give away a plugin that uses the
[SDK](/developers/sdk/), each site that runs it can send your store one small, anonymous count a day. The counts tell you
how many sites run your plugin and which versions, WordPress versions and PHP versions they use.

## What your store collects

A site sends a count once a day, on the SDK's daily check. Your store keeps one row for each install and each product.
The row holds:

| Kept | Notes |
|---|---|
| A fingerprint of the install id | The site makes a random id. Your store keeps only its SHA-256 hash. |
| The plugin version, WordPress version and PHP version | PHP is kept as major and minor only, for example `8.3`. |
| The environment | `production`, `staging`, `development` or `local`. |
| Whether the site is a multisite network | |
| The update channel | `stable` or `beta`. |
| The date first seen and the date last seen | Dates only, never a time of day. |

It does **not** keep an IP address or a country. It makes no check that a site is real: anyone can send a count, so
treat the totals as indicative.

Each value is checked against a strict pattern before it is stored, and a value that fails is dropped. A count over
2 KiB is refused.

## Contact details are opt-in

A site's address and administrator email are never part of the anonymous count. They are sent, and stored, only while the
site owner ticks a box on the plugin's licence screen: "Share this site's address and admin email with the plugin's
author". The box is unticked until they tick it. Never tick it for them in your own code.

When a site opts in, your store adds these to the row: the site address, the admin email and the time it opted in.
They are stored as the site reported them. AccessBay does not check that the address or the email belongs to the sender,
so don't treat them as verified, and don't email them automatically.

A site opts out by unticking the box. It sends one more count at once, which clears the address, the email and the opt-in
time from the row. An opted-in site that deletes the plugin sends a request that deletes its row.

## Turn collection on or off

Go to AccessBay > Settings and open the **Installs** section:

| Setting | What it does |
|---|---|
| Collect install statistics | On by default. Turned off, your store still answers each count but drops it and stores nothing. |
| Active install window | An install counts as active while its last count is at most this many days old. 30 by default (1 to 90). |
| Install statistics retention | Installs that haven't sent a count for this many days are deleted, with any address and email they shared. 180 by default (30 to 730). |

A forget request is honoured even with collection turned off, because the site asked to be forgotten. An opted-in site
sends it when its owner opts out or deletes the plugin. It clears the site address, the admin email and the opt-in time
on that install's row and marks the row erased. The row's anonymous counts stay, so your totals don't change. It has the
same result as erasing the person through WordPress's privacy tools (below).

A daily job deletes expired rows, up to 50,000 a day.

## Reading the numbers

The totals come from two admin REST routes, listed in the [API reference](/api/): `GET /accessbay/v1/installs/summary`,
which gives each product's active installs and their breakdown by plugin, WordPress and PHP version, and
`POST /accessbay/v1/installs/sites`, which lists the sites that opted in, most recently seen first. Both only read data.
The summary needs the `view_accessbay_reports` capability and the sites list needs `manage_accessbay_orders`. Administrators and shop managers have both.

## Export and erase personal data

An opted-in row holds an email address, so it is personal data. AccessBay connects it to WordPress's own privacy tools
under Tools > Export Personal Data and Tools > Erase Personal Data. WordPress looks up rows by the email address in the
request.

- **Export** returns, for each row with that admin email: the product id, site address, admin email, plugin, WordPress
  and PHP versions, environment, first seen, last seen and opt-in time, in a group called "AccessBay install
  statistics".
- **Erase** clears the site address, the admin email and the opt-in time on those rows. The anonymous row itself stays,
  so your totals don't change. That row is marked erased, so the site's later counts store no contact details until it
  opts out and then opts in again by its own choice.

AccessBay also adds suggested wording about these counts to WordPress's privacy policy guide, under Settings > Privacy.

## What the request log keeps

Every request to your store, including a count, is written to the request log. The log keeps the full IP address of the
sender, so you can see who did what. Rows written before AccessBay 1.0.0 keep the shortened address they were saved
with. Request log entries are deleted after the number of days set in Settings > Logging, 90 by default. You can set 0 to 3650 days, and 0 keeps everything.
The log holds no browser identification for these requests. The abuse counters keep only a keyed one-way fingerprint of
the address, for up to two days.

## Limits and abuse

The route that takes counts needs no sign-in. These limits keep one sender from flooding it:

- 60 requests a minute from one address, and 30,000 a minute for the whole route.
- A single address can add 100 new installs a day. An IPv6 or IPv4 network can add 800. The whole route can add 5,000.
  Over a limit, the route still answers as if it stored the count, and stores nothing.
- Your store keeps at most 500,000 install rows.

The route answers 202 whether or not it stored anything, so a sender learns nothing about your data. It answers 400 for
a body that isn't a count and 404 for a product slug your store doesn't serve.

## Your duties as a vendor

If your plugin sends these counts, say so. Name the count in your plugin's readme and privacy text, list what it sends
(see [Network calls](/developers/network-calls/#the-install-ping)), and say where to turn it off. A copy of your plugin
hosted on WordPress.org must leave statistics off, because that site's rules forbid contacting a server without consent.
See [the SDK page](/developers/sdk/#install-statistics).
