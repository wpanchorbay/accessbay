---
title: "Requirements"
description: "The WordPress, PHP and database versions AccessBay needs, and the PHP extensions it checks for."
---
## Software

| What | Minimum |
|---|---|
| WordPress | 6.8 |
| PHP | 8.3 |
| WooCommerce | 10.5 |
| Database | MySQL 8.0, or MariaDB 10.5, through PHP's `mysqli` extension |

### WooCommerce

AccessBay turns paid WooCommerce orders into licences, and it only does that on WooCommerce 10.5 or newer. On an older
WooCommerce, AccessBay's WooCommerce connector does not start: no order is turned into a licence, an admin notice says
"AccessBay needs WooCommerce 10.5.0 or newer; this site has 10.4.1" (with your version), and the WooCommerce version row
in [Health checks](/guide/health-checks/) is critical. The rest of AccessBay keeps working. Update WooCommerce and the
connector starts on the next page load. A pre-release of 10.5 counts as 10.5. WooCommerce 10.5 and newer 10.x run on WordPress 6.8, so a site on WordPress 6.8
or 6.9 can use AccessBay with WooCommerce 10.x (WooCommerce 11.0 needs WordPress 6.9, and 11.1 and later need 7.0). With WooCommerce not installed or not
active, AccessBay behaves as before: the home screen offers to set it up.

## PHP extensions

AccessBay checks these when you activate it. If one is missing, activation stops with a message that names it, before
anything is written to your database.

- **curl**, with SSL support
- **openssl**
- **mysqli**
- **sodium**, or the copy of sodium_compat that WordPress itself bundles. Without the extension AccessBay still works
  and Site Health notes it.
- A working `random_bytes()`, which every supported PHP version has unless the host has broken it.

After activation, AccessBay keeps checking. If curl or openssl disappears later (after a PHP upgrade, for example),
live mode and outgoing connections switch off until it is back, and Site Health says why.

## Database

- AccessBay's tables use the **InnoDB** engine. A table converted to another engine is reported as critical.
- AccessBay needs every query to reach the **same writable database server**. A set-up that sends some reads to a
  replica (a "split" database drop-in, for example) breaks the locking AccessBay relies on; the health checks detect it
  and switch off the features that depend on it.
- `MYSQL_CLIENT_FLAGS` must not include `MYSQLI_CLIENT_FOUND_ROWS`. With it, the database reports matched rows instead of
  changed rows, and AccessBay's rate limiter could never count correctly, so activation refuses it.

## Server caches and optimisers

This matters when your site publishes updates for software you sell or give away. Customers' sites read the release
information from addresses that contain `/meta/`, such as `https://example.com/meta/my-plugin/latest.json`. Keep every
such address out of page caches, CDN rules and page optimisers that rewrite or recompress responses. A damaged answer
means customers' sites don't see your updates.

- **ngx_pagespeed** (some hosting panels, CloudPanel among them, can switch it on): it can answer the first request
  correctly and send later ones compressed without saying so. Add `pagespeed Disallow "*/meta/*";` to the site's
  PageSpeed settings, save, then purge the PageSpeed cache.
- **Other caches, CDNs and optimisers:** exclude every address that contains `/meta/`, then clear the cache.

Afterwards run `wp accessbay health`. The **Caches in front of your site** [health check](/guide/health-checks/) loads
one published update file several times and compares each answer with what AccessBay published, and
`wp accessbay releases publish` does the same for the release it just published. Neither can test an update host that is
not this site's own: from another computer, request the address several times and compare each answer.

## Scheduled tasks

AccessBay runs its background tasks and health checks on WP-Cron and on normal site traffic. If your site sets
`DISABLE_WP_CRON`, run `wp-cron.php` (or `wp accessbay health`) from a system cron every few minutes. See
[Health checks](/guide/health-checks/).
