---
title: "Health checks"
description: "What AccessBay checks about its own server, how to read the Health screen, what each message means and how to fix it, and how to point an uptime monitor at it."
---
AccessBay checks the things it depends on (its secret, the database, background tasks, email, the clock, file storage
and more) and switches off only the features a failing check affects, instead of failing silently or giving wrong
answers.

## Where to see the results

- **The Health screen:** go to AccessBay > Health. This is the main place. It explains each result and offers the
  steps to fix it.
- **Site Health:** in wp-admin, go to **Tools > Site Health**. Each AccessBay check is its own test, named as in the
  table below.
- **WP-CLI:** `wp accessbay health` runs every check now and prints a table. It exits with status 1 when any check is
  critical, so it works in scripts. `--cached` prints the stored results without running anything, and
  `--format=json` prints JSON.
- **REST:** `GET /wp-json/accessbay/v1/health` returns every result and the stored alerts, for users who can manage
  AccessBay. See the [API reference](/api/).

## Reading the Health screen

The screen has one card called **Checks**, headed "What AccessBay verifies about this site, and when it last did."

### The Overall card

The first card, **Overall**, has a status label and a summary.

- When every check passes, it says "All 19 checks pass. Last ran" and the time. The number is how many checks there are.
- Otherwise it counts what needs attention, for example "2 warnings, 1 notice out of 19 checks need attention:", and lists
  each one with its status, its name and its summary. Select a name to jump to its card.

### Statuses

| Status | Meaning |
|---|---|
| Good | The check passed. |
| Notice | Information. Nothing is wrong, or the check could not prove either way. |
| Warning | Something should be fixed, but AccessBay still works. |
| Critical | A feature that depends on this check is switched off until it is fixed. |
| Not run yet | The check has not produced a result. |

### A check's card

Every card shows the check's name, a one-line summary, its status and a message in plain words. Every result has a
message, including a good one.

When a result is a warning or critical, the card also has **What you can do**: at least one step. A step is one of two
things.

- A **link button** that opens the WordPress or AccessBay page where you fix it, such as the plugins list or the general
  settings.
- A **command or setting** in a grey box with a **Copy** button. Select **Copy** and AccessBay shows "Copied". If your
  browser refuses, it says "Could not copy. Select the text and copy it by hand." Paste WP-CLI commands into a terminal
  on your server, and paste `wp-config.php` lines into that file. Where a line needs your own value, the text is a
  placeholder such as `paste-your-long-random-secret-here`. AccessBay never puts a real secret into a step.

A notice can have no step. The card also shows the last error if there was one, when the check **Last run**, and when it
is **Next due**.

<!-- screenshot: the Health screen with the Overall card and one warning card -->

## The checks

| Check | What it looks at | At worst |
|---|---|---|
| AccessBay secret key | `ACCESSBAY_SECRET` is set and valid, and every stored record can be read | Critical |
| AccessBay proxy and HTTPS | HTTPS, and how visitor addresses are read behind a proxy or CDN | Warning |
| AccessBay background tasks | Scheduled tasks and waiting emails run on time | Critical |
| AccessBay request limits | The request limits can count requests | Critical |
| AccessBay database setup | Tables complete and InnoDB, and every query reaching the same writable server | Critical |
| AccessBay customer portal page | A published page with the portal block is chosen under Settings > General | Warning |
| AccessBay email delivery | Providers working, recent failures, credits, webhooks and the daily test email | Warning |
| Object cache | How AccessBay works with a persistent object cache | Notice |
| AccessBay health checks are running | The other checks have run recently | Critical |
| AccessBay server clocks | PHP's clock and time zone against the database's clock | Warning |
| AccessBay PHP requirements | The PHP version and extensions from [Requirements](/guide/requirements/) | Critical |
| WooCommerce version | WooCommerce is at the minimum in [Requirements](/guide/requirements/#woocommerce) or newer | Critical |
| Caches in front of your site | A page cache or CDN that keeps answers it was told not to keep, or one that damages your update information | Warning |
| AccessBay product entitlements | Every software product grants an entitlement | Critical |
| Paid orders for products that are not connected | Recent paid WooCommerce orders for products with no AccessBay price | Warning |
| WooCommerce products managed from AccessBay | Each WooCommerce product AccessBay manages still matches AccessBay | Critical |
| AccessBay release signing (proof that a release file is genuine) | Signatures verify against the published key list | Critical |
| AccessBay file storage | Release files can be written, found and removed | Critical |
| AccessBay file storage is private | Nobody can download stored files without a licence | Critical |

A critical result switches off only what depends on it. For example, without the secret, live licences can't be
issued, and while the request limits can't be counted, the routes it protects answer `503`. Everything switches back on by
itself once the check passes again: a critical check is re-run every 10 minutes.

## What each message means

### Secret key

Checks that AccessBay has a secret and that every record it stored can be opened with it. See
[The secret key](/guide/secret-key/) for how the secret works.

- **"The secret key is not in the right format".** The secret key AccessBay was given (`ACCESSBAY_SECRET`) is not in the expected format. Live mode and
  saving live credentials are blocked. The steps offer a `define( 'ACCESSBAY_SECRET', ... )` line to correct it in
  `wp-config.php`, or restoring the key file.
- **"AccessBay is creating its test-mode key".** Reload the screen. If it stays, run `wp accessbay keys init`.
- **"The secret key file cannot be used".** The web server user can't read the file, or it is unusable. Give the web
  server user read access without making the file readable by everyone, or restore it from a backup with
  `wp accessbay keys restore`. The step `ls -l ../accessbay-private/ wp-content/accessbay-private/` shows who owns it.
- **"The secret key file is missing".** Usually the database was copied to another host, or its name or table prefix
  changed. Run `wp accessbay keys restore`, or restore the file from a backup.
- **"AccessBay is using a generated test-mode key".** Fine for testing. Before going live, run `wp accessbay keys init`,
  or define `ACCESSBAY_SECRET` in `wp-config.php`, then run `wp accessbay keys rotate`.
- **"The secret key file is waiting for its exposure check".** The file sits inside `wp-content` and AccessBay checks
  every few hours that the web can't reach it. To skip the wait, define `ACCESSBAY_SECRET` in your environment or server
  config, or move the file above the web root. `wp accessbay health` runs the check again now.
- **"AccessBay has no secret key".** On a new site run `wp accessbay keys init`. On a restored site run
  `wp accessbay keys restore`. Or define `ACCESSBAY_SECRET`.
- **"The secret equals the stored test-mode key".** Run `wp accessbay keys rotate --generate`, or set a new
  `ACCESSBAY_SECRET` and run `wp accessbay keys rotate`.
- **"The secret was exposed publicly".** Treat it as leaked. Run `wp accessbay keys rotate --generate`, then
  `wp accessbay keys rotate`.
- **"Some records are under a key no secret can open".** AccessBay answers `503` for them. Restore the key file, or list
  the old secret in `wp-config.php` with `define( 'ACCESSBAY_SECRET_PREVIOUS', 'paste-the-old-secret-here' );` and run
  `wp accessbay keys rotate`.
- **"Some records are still under an older key".** Run `wp accessbay keys rotate`.
- **"The generated test-mode key is still stored".** Run `wp accessbay keys rotate`.
- **"The secret key file needs attention".** Follow the Site Health link, then run `wp accessbay health`.
- **Good: "AccessBay has its own secret".** It names where the secret comes from and reminds you to keep a copy of the
  recovery key (`wp accessbay keys recovery`).

### Proxy and HTTPS

- **Good: "Proxy and HTTPS settings look right".**
- **Warning: "Proxy or HTTPS settings need attention".** It lists what it found. One finding is that the site address is
  `https` but PHP does not see the request as HTTPS, which means the server or proxy is not passing HTTPS through to
  WordPress. It adds that request limits currently count per proxy. Open WordPress Site
  Health, and run `wp accessbay proxies show` to list the proxies AccessBay trusts. The **Trusted proxies** and **Behind
  Cloudflare** settings are under Settings > Network.
- **Notice: "Proxy checks are not ready yet"** (or "HTTPS looks right; proxy checks are not ready
  yet"). AccessBay doesn't check yet for proxies or CDNs it doesn't trust. Nothing is wrong. The step shows the trusted proxies.

### Background tasks

- **Good: "AccessBay background tasks are running on time".**
- **"AccessBay background tasks are N minutes behind".** A warning once the delay passes the **Delay warning** setting (10 minutes by
  default), and critical at 60. Run `wp accessbay jobs run` to clear the backlog. For a lasting fix, ask your host to run WP-Cron from a
  server cron job, with a line like
  `* * * * * cd /path/to/wordpress && wp cron event run --due-now >/dev/null 2>&1`.
- **"N background tasks failed and were set aside".** Open AccessBay to see them. `wp accessbay jobs list` lists them.

### Request limits

- **Good: "Request limits are saved correctly".**
- **"Request limits can't be saved".** Customers and sites that contact AccessBay get an "unavailable" error. Open Site Health, and run `wp db check`.
- **"Request limits are not counting".** A database setting (the `CLIENT_FOUND_ROWS` flag) or a `db.php` drop-in stops it
  counting. Look at `ls -l wp-content/db.php`, then run `wp accessbay health`.
- **"Extra request-limit check is off".** Add `define( 'ACCESSBAY_DB_SECOND_SESSION', true );` to
  `wp-config.php` to let AccessBay prove that a second database connection sees its writes.
- **"Extra request-limit check could not finish".** The database refused a second connection. Ask your host about the
  per-user connection limit.
- **Critical: "The database may be split across servers".** Your database may be spread across several servers that are out of step,
  so request limits could be bypassed. Public AccessBay requests stay unavailable until this passes.
  Point the site at a single database server for writes, or ask your host to, then run `wp accessbay health`.

### Database setup

- **Good: "The database setup is correct".**
- **Critical: "The database setup can't protect AccessBay's data".** It lists what is wrong: a replica-routing `db.php`,
  tables that are missing or not InnoDB, missing unique keys, or a migration that did not finish. Issuing licences,
  activating sites and opening sign-in links are paused until it is fixed. Checking and deactivating licences still work.
  Open the plugins list to look for a database plugin, run
  `wp db query "SHOW TABLE STATUS LIKE '%accessbay%'"`, then `wp accessbay health`.

### Customer portal page

- **Good: "The customer portal page is set".**
- **Warning: "No customer portal page is set" or "The customer portal page can't be used".** The page was deleted or
  trashed, is not published, or lacks the portal block or the `[accessbay_portal]` shortcode. Choose a page under
  Settings > General > Customer portal page, or add a new page. The steps are **Open general settings** and **Add a
  new page**. See [the portal page](/guide/installation/#the-customer-portal-page).

### Email delivery

- **Good: "Email is being delivered".**
- **Warning: "Email delivery needs attention".** It lists what it found: `wp_mail` is the only provider, a provider is
  paused after repeated failures, a provider's last test failed, credits ran out or will in a number of days, a provider
  with a webhook reported nothing for 7 days, emails failed every retry in the last 24 hours, the primary provider
  failed in the last 24 hours, the site's own mail failed in the last 24 hours, or a provider refused the daily test
  email. It adds that licence keys and downloads stay on screen after purchase, so customers are not blocked. The step
  **Open email providers** takes you to the fix. See [Email setup](/guide/email/).
- **Notice: "The daily email check is on hold".** This site is not a production site, so the daily test email is held.
  Add the recipient to the staging email addresses to try it.
- **Notice: "No email has failed recently".** The daily test email is off, so the check judges from real sends only.

### Object cache

A notice only: "An object cache is active" or "No object cache is active". AccessBay works the same
either way.

### Health checks are running

- **Good: "Health checks are running on time".**
- **Warning: "Some health checks are overdue" (with the names) or "Health checks have not run on traffic in the last 24
  hours".**
- **Critical: "Health checks have not run for over 3 days".**

Run `wp accessbay health` once, and set up a system cron as described under "When checks run" below.

### Server clocks

- **Good: "Server clocks agree".**
- **Warning: "Server clocks disagree".** The database clock and PHP's clock differ by more than 60 seconds, or PHP's
  default time zone is not UTC because a plugin or the server changed it. Times AccessBay records are still UTC. The
  steps open WordPress's general settings (time zone) and show `date -u`, the server time. Ask your host to sync the
  clocks with NTP.

### PHP requirements

- **Good: "This server has everything AccessBay needs".**
- **Critical: "This server is missing something AccessBay needs".** Typically curl with SSL or openssl. Live mode and
  outbound requests are refused until it is fixed.
- **Warning: "The PHP zip extension is missing".** Release uploads are refused. A warning "Some query filters do not apply
  to AccessBay" means something is changing the database queries.
- **Notice: "AccessBay uses WordPress's built-in encryption code".** Your server does not have the PHP "sodium" extension, so encryption runs
  in slower PHP code: correct, but slower. You can ask your host to enable the extension. Nothing needs to be done otherwise.

Open Site Health's debug information, and run `php -m` to list the extensions.

### WooCommerce version

- **Good: "WooCommerce is new enough for AccessBay".** Or "WooCommerce is not active", which this row does not treat as a fault.
- **Critical: "AccessBay needs WooCommerce 10.5.0 or newer; this site has X".** AccessBay's WooCommerce connector is off,
  so paid orders do not become licences, and an admin notice says the same. Update WooCommerce; the row clears on the
  next daily run (or run `wp accessbay health`).
- **Warning: "A WooCommerce feature is switched off".** Some AccessBay features need a newer WooCommerce than the minimum.
  When your WooCommerce is older than a feature needs, the row names the feature and says "Needs WooCommerce X; this site
  has Y". The feature stays off, and the screen where it would appear says the same, until WooCommerce is updated. No
  feature needs more than the minimum in 1.0, so you will not see this warning yet.

### Caches in front of your site

The check loads a test page twice. Once you have published a release, it also loads that release's update file up to
four times, as a customer's site does, with and without compression.

- **Good: "No cache in front of the site ignores AccessBay's headers".** When the update file was tested too, the card
  says it came back unchanged.
- **Warning: "Your update information is arriving damaged".** The update file came back different from what AccessBay
  published, so customers' sites may not see updates. A page optimiser or cache is a common cause (ngx_pagespeed, for
  example). Exclude every address that contains `/meta/` from it, clear its cache, then run `wp accessbay health`. See
  [Server caches and optimisers](/guide/requirements/#server-caches-and-optimisers). If nothing caches the address,
  check that no static file or other application answers it.
- **Warning: "A cache is storing pages AccessBay asked it not to store".** Exclude `/wp-json/accessbay/*` from
  the cache, and make uptime monitors `POST` the health ping. Open the plugins list to look for a caching plugin, then
  run `wp accessbay health`.
- **Notice: "Cache check can't reach your site" or "Cache check unfinished".** The site's domain points at a private address or the test request failed, so
  AccessBay could not tell.

### Product entitlements

- **Good: "Every AccessBay software product grants an entitlement".**
- **Critical: "AccessBay software products grant no entitlement".** It is a warning if only draft products are affected.
  Licences sold for them can't be activated on a site. Products created in AccessBay get an entitlement
  automatically, so these were written another way. Archive each one and create it again under a new slug. The step
  **Open products** takes you there.

### Paid orders for products that are not connected

Looks at paid WooCommerce orders from the last 30 days. It runs every hour.

- **Good: "Every recent paid WooCommerce order is connected to AccessBay".**
- **Warning: "Paid WooCommerce orders include products that are not connected to AccessBay".** Customers paid for a
  product or variation that has no AccessBay price. A product with no connection got no licence key. A variation with
  no connection of its own got the price and licence terms of its parent product. Connect each one, then fix the
  orders that were already paid. The AccessBay alerts list them. The step **Open WooCommerce products** takes you to
  the products list. When a product is connected in the other mode only (for example it was connected in test mode
  and the order was paid in live mode), the message adds "Connected in the other mode only" and names it, unless it was deleted from WooCommerce. Connect it
  in the mode the order was paid in. Switching mode in Settings can copy the connections for you, but only for orders placed after the copy: orders AccessBay has already recorded keep their mode and price, and an order placed or paid before the copy that AccessBay has not processed yet gets an alert and no licence key, even if it is paid later. Pause sales and let pending orders finish before you switch.

### WooCommerce products managed from AccessBay

Checks the WooCommerce products that AccessBay creates and keeps up to date. It runs every 15 minutes. See
[Manage WooCommerce products from AccessBay](/guide/woocommerce/).

- **Good: "Every managed WooCommerce product matches AccessBay".**
- **Critical: "Some managed WooCommerce products are gone from WooCommerce".** Open each product in AccessBay and
  choose **Recreate in WooCommerce**.
- **Warning: "Some managed WooCommerce products are not in sync with AccessBay".** A product did not sync, or someone
  changed it outside AccessBay. AccessBay tries again every 15 minutes. Open the product in AccessBay to see the
  error and sync it again.

### Release signing

- **Good: "AccessBay signatures verify".**
- **Warning: "AccessBay hasn't published its list of signing keys".** Run `wp accessbay keys show`, then
  `wp accessbay keys publish`.
- **Critical: "Release signatures don't match the published keys".** Compare the signing key with the published list, and publish the
  list again with `wp accessbay keys publish`. Publishing is refused until it verifies.
- **Warning: "AccessBay can't sign releases yet".** Neither `ACCESSBAY_SECRET` nor the secret key file is available. Run
  `wp accessbay keys init`, or define your own secret.

### File storage

- **Good: "AccessBay file storage works".**
- **Critical: "AccessBay file storage is not working".** Downloads stay off. Make sure the storage folder exists and the
  web server user may write to it. `ls -ld ../accessbay-storage accessbay-storage` shows who owns it. Then run
  `wp accessbay health`.

### File storage is private

- **Good: "AccessBay file storage is private".**
- **Critical: "AccessBay file storage can't be used".** The folder can't be created, or it is inside the plugins folder.
- **Critical: "AccessBay file storage is open to the public".** A test file could be opened from the web, so paid files could be
  downloaded without a licence. Downloads stay off. Add a line like
  `define( 'ACCESSBAY_STORAGE_DIR', '/path/outside/the/web/root/accessbay-files' );` to `wp-config.php` with a folder your
  web server can write to but does not serve.
- **Warning: "File storage privacy not confirmed".** AccessBay could not run the test. If you know your web server does not
  serve the folder, tick "I have checked that this folder cannot be opened from the web" on the card and select
  **Confirm folder is private**. Or move the folder as above.
- **Info: "AccessBay file storage is not tested yet".** The check first ran from the command line (WP-CLI or a server cron
  job), before AccessBay knew your web server. Downloads stay off. Try to download a file, or to upload a release, in a
  browser. AccessBay refuses that first try, notes the web server and then runs the test by itself. Wait a minute and try
  again. To test at once, run `wp accessbay health` after the refused try. Only a refused download or upload does this;
  opening other pages does not.

## When checks run

Checks run in the background on normal site traffic, on WP-Cron, and from WP-CLI. A request runs at most one check
that is due, so visitors don't notice. On a quiet site, or one that sets `DISABLE_WP_CRON`, run `wp-cron.php` or
`wp accessbay health` from a system cron every few minutes. Otherwise results grow old: the "health checks are
running" check warns, and turns critical (making the ping answer `503`) when a result is more than three days old.

The background-tasks and checks-running checks also email the site's admin address, at most once a day each, because
the queue that would normally send an alert is the thing that failed.

Once one of these two checks has sent an alert email, its row on the Health screen adds a line under it:

- **"Alert email sent {time}. This check sends at most one a day, so the next one waits until {time}."** The first time
  is when the last email went out. The second is the earliest the check may send another.
- **"Alert email last sent {time}. The next one goes out if this check gets worse again."** The day has passed, so
  nothing holds the next email back.

A check that has never sent an alert email shows no line. The REST response of `GET /wp-json/accessbay/v1/health` carries
the same two times on each check as `last_alert_at` and `next_alert_at` (`null` when there is none).

## Critical alerts

Some problems mean a paying buyer may be left without a licence key. AccessBay keeps these as **critical alerts**. Every
other alert is a notice and never fails the health ping or sends email.

A critical alert is one of these:

- A paid WooCommerce order has no AccessBay fulfilment after two hours, or its key email was not sent (see below).
- A fulfilment is still waiting after its retries, or it failed.
- A partial refund left the buyer's access live, or a paid line has no price mapped to a product.
- A real payment arrived while AccessBay is in test mode. The buyer gets a live licence key, but it does not work until
  you switch AccessBay to live.
- A real payment arrived and AccessBay has no secret key, so the licence waits. Run `wp accessbay keys init`. AccessBay
  raises this once per order and keeps trying for 30 days after the payment.
- AccessBay stopped trying after those 30 days, so the buyer still has no licence key. Run `wp accessbay keys init`, or
  `wp accessbay keys restore` if this site had a key before. Then change the order's status to Processing and back to
  Completed: AccessBay issues the licence.
- AccessBay could not record whether a payment was real or a test, so it issued no licence key. Look the payment up in
  your payment provider, add the custom field `accessbay_payment_mode` to the order with the value `live` or `test`, then
  change the order's status to Processing and back to Completed. The alert comes again if the field says anything else.
- AccessBay used that custom field to decide whether a payment was real or a test. If you did not set the field, look the
  payment up, and revoke the licence key if the field is wrong.
- A paid product is connected in the other mode only (test or live), so no licence key was issued. Connect it in the
  order's mode, then issue that buyer's key by hand.
- A buyer's email failed, was refused (the address is blocked or bounced), is held because its recipient is not on the
  staging email addresses of a site that is not production, or has waited in the queue for more than 30 minutes. An
  email held because its order is a test order raises its alert at most once a day.

These WooCommerce alerts are notices. The Health screen lists them until you clear them. They do not fail the health ping,
send email or show the red banner:

- An order paid with a payment method that does not say whether a payment is real or a test (or with nothing to pay)
  followed AccessBay's mode. Check that the payment arrived.
- An order is in Processing with no payment recorded, so no key was sent. Set it to Completed when it is paid. AccessBay
  raises this once for each payment method, never for cash on delivery. See
  [Orders paid offline](/guide/woocommerce/#orders-paid-offline).
- A product was added to an order after it was paid, or a quantity was raised, so the addition has no key. Issue it by
  hand.

A critical alert is **open** for 24 hours after it was last raised, or until you clear it. An alert names its order numbers (never a
customer's name or email), how many times it happened, and when it first and last happened. Clear one once you have dealt
with it: it then stops counting for the health ping and for the emails below at once, and opens again if the problem
happens again.

### Where you see open alerts

- **On the Health screen.** An **Open alerts** card above the checks lists each open alert and notice in words (for example "Making
  the licence key for a paid order failed"), how many times it happened, when it first and last happened (in your
  browser's time zone), and its order numbers. Each order number opens the Orders list searched for that number.
  **Clear** closes one alert. The card is not there while nothing is open.
- **On every AccessBay screen.** While a critical alert is open, a red banner at the top says so and links to Health.
  One open alert is named in the banner; more than one is counted. It is announced to a screen reader as a status
  message. Only people who can manage AccessBay settings see it, in AccessBay Free and AccessBay Pro alike.
- **Not twice for email providers.** When an email provider is failing, AccessBay already shows its own notice, "Email
  delivery has a problem", with a link to Email providers. While that notice is showing, the banner leaves buyer-email
  alerts out of its count, so the same cause is not announced twice. Every other alert still shows in the banner, and the
  Health screen always lists all of them.

**What the key-email check looks at.** Once a day AccessBay compares the WooCommerce orders paid in the last two days
with its own. A fulfilled order counts as delivered only when its key email was accepted by a provider, or was held by
the send guard on a site that is not production. A key email that is still queued, failed, bounced, held for another
reason or dead-lettered after the two-hour grace, or never queued at all, raises the alert and names that status. For the orders it
looks at (paid in the last two days, and more than two hours ago), the same check makes AccessBay try again to issue a
missing key.

**Queued too long and held emails** are checked when the health ping runs and on every AccessBay admin screen, not only
from the background task runner, so a stopped queue is still found.

### Alert emails

AccessBay emails the site administrator's address about open critical alerts, through the same providers and send guard
as its other email ([Email setup](/guide/email/)). Choose how often under **Settings > Email settings > Critical alert
emails** (`alert_cadence`; the setting shows its own help text there):

- **Hourly** (the default): one email an hour listing the critical alerts opened or raised again since the last one.
- **Daily**: the same, once a day.
- **Immediately**: one email for each alert, and another only when a new order joins it.

Nothing is sent when no critical alert is open, and a second run in the same hour or day sends nothing more. The email
holds alert codes, times, counts and order numbers only: no licence key, customer email or name, or secret. It goes
only to your own site administrator; AccessBay sends nothing to WPAnchorBay or any other third party.

Open alerts are also listed by `GET /wp-json/accessbay/v1/admin/alerts` (for the manage capability) and cleared with
`POST /wp-json/accessbay/v1/admin/alerts/clear` and the alert's `code`.

## Health ping for an uptime monitor

Point an external monitor at the health ping:

```sh
curl -X POST https://example.com/wp-json/accessbay/v1/health/ping
```

It answers `200` with `{"status":"ok","age":120}` while nothing is critical, and `503` with
`{"status":"critical","age":120}` when something is. It also answers `503` while a critical alert is open
(see [Critical alerts](#critical-alerts)), and then adds `"alerts"`, the number of open alerts:
`{"status":"critical","age":120,"alerts":2}`. The ping reads what AccessBay has stored and makes no network call.
`age` is the number of seconds since the newest check result
(`null` before any check has run). Use `POST`: a monitor that can only send `GET` can use the same address, but a cache
in front of the site may answer a `GET` from its copy.

The ping is limited to 60 requests a minute per client and 6000 a minute for the whole site. A `429`, or a `503` with
the error code `accessbay_temporarily_unavailable`, means the site is being flooded or its request limits are down, not
that a check failed. Alert on it separately from a `503` that says `"status":"critical"`.

## Settings

Two settings change how the checks behave. Both are on the Settings screen ([Plugin settings](/guide/plugin-settings/)).

- **Delay warning** (Settings > General): how many minutes a due background task or waiting email may wait before the
  background-tasks check warns (1 to 59, default 10). It turns critical after 60 minutes.
- **Send a daily test email** (Settings > Email settings): off by default. When on, a daily test email goes to **Daily
  test email recipient**, or to the site administrator's email when that is empty ([Email setup](/guide/email/)). An
  address alone does not turn it on.
