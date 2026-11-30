---
title: "SDK"
description: "Add AccessBay licensing to your own WordPress plugin with the SDK. Install it, prefix it, configure it, test it and release it."
---
The AccessBay SDK is a small PHP library you build into a WordPress plugin you sell. It activates a licence key
against your own AccessBay install, checks that every answer is signed by that install, and tells your plugin whether
the licence is active. It also supplies a licence screen, WP-CLI commands and a Site Health test, so you write none of
them.

**Status.** The SDK is in beta (version 0.2.0-beta.2). It includes the licence client, update delivery (WordPress offers
your customers a new version and the SDK checks its signature and SHA-256 before installing it), free products and
install statistics.

The SDK never talks to anyone but the AccessBay install you configure. The [network calls](/developers/network-calls/)
page lists every request it makes and every field it sends. **One of them is a daily install ping that is on by
default.** See [Install statistics](#install-statistics) for what it sends and how to turn it off, and what you must tell
your customers.

## Requirements

- PHP 7.4 or newer on the sites that run your plugin. The SDK uses no newer syntax.
- An AccessBay install of your own, reachable over `https`, with your product set up on it. Its address is your
  `server_url`, and the product's slug is your `product`.
- To build your plugin: Composer, PHP 8.1 or newer (Strauss needs it), and a network connection for Composer. The
  finished plugin still runs on PHP 7.4.

## Install with Composer

AccessBay has no public package registry, so you don't install the SDK with `composer require` from Packagist. Each
AccessBay release ships the SDK as a versioned zip beside the plugin zips: `accessbay-sdk-<version>.zip` and its
`.sha256` file. Check it with `sha256sum -c accessbay-sdk-<version>.zip.sha256`, then unpack it next to your plugin's
`composer.json`. You get one folder, `accessbay-sdk/`, holding `src/`, `composer.json`, `LICENSE`, `README.md`,
`CHANGELOG.md` and `example-plugin/`. Point a Composer `path` repository at that folder. The package name inside it is
`wpanchorbay/accessbay-sdk`, and its version (in `composer.json` and the newest `CHANGELOG.md` heading) is the SDK's
own, not the AccessBay plugin's. The example plugin in `example-plugin/` does the same, and so does the sample below.
Keep `accessbay-sdk/` out of your own release zip: your plugin ships only the copy Strauss prefixes. The
constraint `^0.2@beta` takes fixes within 0.2 and never a breaking 0.3 or 1.0; a `^0.1` constraint does not take 0.2,
so raise it when you move up.

## Prefix it with Strauss

Never ship the SDK under its own namespace. If two plugins on one site both did, PHP would load one copy for both. The
SDK would then refuse to run (see [Two vendors on one site](#two-vendors-on-one-site)). Strauss copies the SDK and its
one dependency, `paragonie/sodium_compat`, into a folder and renames their namespaces and classes to a prefix you choose.

Choose three prefixes that belong to you: a namespace, a class prefix and a constant prefix. This `composer.json` is the
example plugin's with a different vendor name:

```json
{
  "name": "acme/acme-pro",
  "type": "wordpress-plugin",
  "license": "GPL-2.0-or-later",
  "repositories": [ { "type": "path", "url": "./accessbay-sdk", "options": { "symlink": false } } ],
  "require": {
    "php": ">=7.4",
    "wpanchorbay/accessbay-sdk": "^0.2@beta"
  },
  "require-dev": { "brianhenryie/strauss": "0.30.*" },
  "config": { "sort-packages": true },
  "extra": {
    "strauss": {
      "target_directory": "vendor-prefixed",
      "namespace_prefix": "Acme\\Vendor\\",
      "classmap_prefix": "Acme_Vendor_",
      "constant_prefix": "ACME_VENDOR_",
      "delete_vendor_packages": true,
      "override_autoload": { "paragonie/sodium_compat": { "classmap": [ "src/" ] } },
      "exclude_from_copy": { "file_patterns": [ "#paragonie/sodium_compat/(lib|namespaced)/#", "#paragonie/sodium_compat/autoload#" ] }
    }
  }
}
```

Keep the `override_autoload` and `exclude_from_copy` lines. With Strauss's defaults, some of `sodium_compat`'s global
classes stay unprefixed.

Build it:

```sh
composer install
vendor/bin/strauss
```

Strauss's own autoloader doesn't list every class it writes. The example plugin therefore replaces it with a classmap
of the whole `vendor-prefixed/` folder. Run this in the folder that will become your plugin, after copying
`vendor-prefixed/` into it from the build folder:

```sh
rm -rf vendor-prefixed/autoload.php vendor-prefixed/composer
printf '{ "autoload": { "classmap": [ "vendor-prefixed/" ] } }\n' > composer.json
composer dump-autoload --classmap-authoritative
rm composer.json
```

That produces `vendor/autoload.php`, which your main plugin file requires. `example-plugin/build.sh` does all of this
and zips the result; copy it as the start of your own release script.

## Start the client and set the config

Call `Client::boot()` while your main plugin file loads, never on the `init` hook. This is the example plugin's whole
integration, with the Strauss namespace from above:

```php
<?php
/**
 * Plugin Name: Acme Pro
 * Version: 1.0.0
 * Requires PHP: 7.4
 * Update URI: https://updates.example.com/acme-pro/
 */

defined( 'ABSPATH' ) || exit;

require_once __DIR__ . '/vendor/autoload.php';

$acme_client = \Acme\Vendor\AccessBay\Sdk\Client::boot(
	array(
		'server_url'  => 'https://licences.example.com',
		'product'     => 'acme-pro',
		'public_keys' => array( 'your-kid' => 'base64 public key from your AccessBay install' ),
		'plugin_file' => __FILE__,
	)
);
```

Pass `server_url`, `product` and `public_keys` as a literal array, as above. Don't pass them through a filter: a filter
would let any snippet on the site swap your licence server or your signing keys.

`boot()` registers hooks and reads no option and runs no query on a front-end request. Calling it again for the same
plugin folder returns the first client.

| Key | Required | Meaning |
|---|---|---|
| `server_url` | yes | The origin of your AccessBay install, such as `https://licences.example.com`. It must start with `https://`. `http://` is accepted only for a local server (loopback or private address) when the site's environment type is `local` or `development`. |
| `product` | yes | Your product's slug on the install: lower-case letters, digits, `_`, `.` and `-`, starting with a letter or digit, at most 64 characters. |
| `public_keys` | yes | A map of key id to the base64 Ed25519 public key. See [The public key](#the-public-key). |
| `plugin_file` | yes | The absolute path of your main plugin file. `__FILE__` in that file is right. |
| `cli_command` | no | The WP-CLI command name. Defaults to the product slug. |
| `admin_page` | no | `true` (the default) shows the SDK's licence screen. `false` hides it so you can build your own on the client's methods. |
| `offline_grace_days` | no | Whole days from 1 to 30, default 7. How long the plugin keeps a licence usable when the server can't be reached. It can only shorten the deadline the server signed, never lengthen it. |
| `messages` | no | Your own wording for the SDK's screen texts, as a map of message id to text, for example `'page_title' => 'Acme Pro licence'`. |
| `mode` | no | `live` (the default), or `test` when `server_url` is a store in test mode. A live client refuses a test licence's answer, and the reverse. See [Test mode and live mode](#test-mode-and-live-mode). |
| `access` | no | `licensed` (the default), or `public` for a free product that needs no key. See [Free products](#free-products). |
| `stats` | no | `true` (the default) or `false`. Whether the SDK sends the daily install ping. Only a boolean is accepted; anything else is a config error. See [Install statistics](#install-statistics). |
| `meta_url` | no | Where the updater reads the release information. Defaults to `https://{host of your Update URI}/meta/`. |
| `account_url` | no | Your page where a buyer manages the licence (https). When set, the licence screen links to it beside the reason updates stopped. |

**A bad config sends nothing.** If a required value is missing or malformed, `server_url` isn't `https`, the plugin
file can't be read, or a public key isn't 32 bytes once decoded, `boot()` returns a client with the status
`unconfigured`. That client makes no network request, every method returns a failed result naming the key at fault, and
administrators see an error notice on the Plugins screen. Each request that boots it writes one line to the PHP error
log. In a `local` or `development` environment with `WP_DEBUG` on, `boot()` throws a `ConfigException` instead, so you
can't miss the mistake. It never throws on `staging` or `production`: a notice is a smaller problem for your customers
than a blank screen.

## Update URI

Put an `Update URI` header on your main plugin file, with an `https` address on a domain you control, as the example
does. WordPress uses the header's host to choose which filter offers updates for the plugin, and the updater uses the
same host as the default place to read the public release information, unless you set `meta_url`.

## The public key

Your AccessBay install signs every answer. The SDK accepts an answer only if it verifies against a key you pinned in
your plugin, and it never fetches a key.

On the AccessBay install, run:

```sh
wp accessbay keys show
```

Among the lines it prints is `Signing key:` followed by JSON holding `kid`, `alg` and `pk`. Put `kid` and `pk` into
`public_keys` as `array( 'kid' => 'pk' )`. An answer signed with a key id that isn't in your map is refused.

The map can hold more than one entry. To rotate a key without a gap, ship a release that carries both the current
and the next key before your install starts signing with the next one.

## Use the licence in your plugin

`boot()` returns the client. Keep it where the rest of your plugin can reach it.

```php
$acme_client->status()->code;            // active, grace, lapsed, suspended, inactive, invalid or unconfigured
$acme_client->entitled( 'acme-pro' );    // true when the signed entitlements include this slug
$acme_client->updates_allowed();         // true only when the status is active or grace
$acme_client->masked_key();              // the stored key with only its last four characters visible

$acme_client->on_status_change(
	function ( $current, $previous ) {
		// Called whenever the status code changes. Both arguments are Status objects.
	}
);
```

`status()` also gives you `reason` (for display only), `checked_at`, `access_until`, `grace_until`, `expires_at` (the licence's own end in unix seconds, `0` for no expiry), `entitlements` and
`staging`. `activate( $key )`, `deactivate()` and `validate()` each return an `Outcome` with `ok`, `status`, `code`,
`message`, `retry_after` and `server_code`. A refused key, a full licence or a network failure comes back as an
`Outcome` and never throws.

Gate features on `entitled()`, not on `status()`. A lapsed licence stops updates and support, not features the customer
already bought. `entitled()` stays true through `active`, `grace`, `lapsed` and any network failure. It turns false
only when your install reports the licence revoked, held or void, or when the site never had a verified activation.
To switch features off when your install reports a licence revoked, held or void, check for `status()->code === 'invalid'`.

A licence the seller has put on hold shows the status line **Suspended by the seller. Contact <store> for help.** on the
licence screen and in Site Health. The store is the host of your update URL. The status code is `suspended`.

Only signed fields decide the status. The status, seat counts and messages in the server's answer that aren't signed
are shown to the user and never grant access.

## The licence screen

With `admin_page` left on, the SDK adds one page under **Settings**. By default it is named after your plugin (its Plugin Name header); the `page_title` message changes that. It has:

- the licence **Status** and, once activated, **Expires** (a date, or "No expiry"); Site Health adds **Verified until**;
- the key, shown masked, with **Reveal key**, **Activate** and **Deactivate** buttons;
- a note, **Staging site: this activation does not use a seat.**, when your install counted the site as staging;
- an **Updates** row, shown whenever there is a reason to give, that says why (see below). A site with no active
  licence sees it too, though that site still gets the update row;
- a **Check again** button, shown once a key is stored, with the help text "Asks the licence server now, instead of
  waiting for the next daily check."

Only users who can manage options see it, and every action checks a nonce first. A row under your plugin on the Plugins
screen links to the page whenever the licence isn't active. The SDK adds no top-level menu, dashboard widget or
redirect. Its notices appear on the Plugins screen and on its own page, and nowhere else.

The SDK also registers, for each copy:

- WP-CLI: `wp your-command license status`, `activate <key>`, `deactivate` and `recheck`. Use `activate -` to read the
  key from standard input, because a key given as an argument shows in the process list. `recheck` forces a licence
  check now. A command that fails exits with status 1 and prints the result code, never the key. `your-command` is your
  `cli_command`.
- A Site Health test that reports the licence status and expiry, and a debug section. Neither shows the key.
- A daily check of the licence that is planned once a key is stored.

Translate the SDK's texts in your own text domain, using the `messages` key. The SDK can't use yours.

### When updates are stopped

Updates stop while the licence status is suspended, expired past its grace period or revoked, and while the licence
server's last refusal is unsigned and so not confirmed. Then:

- WordPress is offered no update for your plugin, so its update row is hidden, because the download would be refused.
  Automatic updates for your plugin stop too.
- The licence screen shows an **Updates** row with the reason. The reasons are the messages `stopped_suspended`,
  `stopped_lapsed`, `stopped_invalid`, `stopped_inactive`, `stopped_unconfirmed` and `stopped_unconfigured`; you can
  reword each through `messages`. When you set `account_url`, the row also links to it ("Open your account").
- A stopped licence is asked again on every normal update check, so a lifted suspension shows on the next check
  instead of after the daily one. A site that was never activated is not counted as stopped: it still sees the update
  row, and the licence screen's Updates row tells it to activate a key.
- **Check again** validates the licence with the licence server now, skipping the saved answer, and clears
  WordPress's list of available updates, so a lifted suspension shows at once. It needs the same permission and nonce
  as the other buttons.

A free product (`access: 'public'`) has no licence, so none of this applies to it: it never shows the Updates row or
Check again.

### When a site is removed from the licence

The store owner (in AccessBay) or the customer (in their account) can remove a site from a licence. The licence server
then answers that site's next call with `accessbay_activation_ended` (HTTP 403):

- `/licenses/validate`, after the key matched but the site has no active activation, when the site's newest activation
  was removed by a person;
- `/activations/heartbeat` and `/packages`, for an activation token whose activation a person removed, as long as no
  newer activation exists for the same site;
- `/licenses/activate` with `refresh: true` (the updater's own re-activation) for such a site.

The answer's `data.activation` is the removed activation's id. The SDK acts on it only when it equals the activation id
it stored from a signed answer: it turns paid features off, keeps the key, and does not re-activate by itself. A typed
**Activate** is the only way back. Activations a site ended itself (its **Deactivate** button, uninstall, or "Free the
seat" on a copy) never produce this answer, and a site that activated again since is never matched to its older,
removed activation.

To restore, the buyer presses **Activate** with the key field left empty: the SDK sends the saved key, and the server
takes a seat as for a new activation. An `accessbay_activation_ended` whose `data.activation` is missing or names
another id is read as an unconfirmed refusal: paid features stay on to the signed deadline and the token is kept.

### When the site's address changed (a copy or a move)

Each time a signed activate or validate answer arrives, the SDK stores the address `get_option( 'home' )` returns.
`WP_HOME` and the `option_home` filters apply to it; the `home_url` filter, where multilingual plugins change the
address per request, does not. The address is kept as an HMAC (scheme and host lowercased, trailing slash removed)
under a random per-install salt, plus a base64url copy shown on the screen, so a clone made with `wp search-replace`,
a host's staging tool or a migration plugin, which rewrites every stored URL along with `home`, still reads as a copy.
When the address later differs from the stored one, the site is a copy (a clone, a staging copy) or it moved, and the
SDK never frees a seat by itself:

- `Uninstaller::run()` sends no deactivate, so deleting the plugin from a copy leaves the original site's seat alone.
  It still deletes the copy's own options.
- The updater's automatic re-activation (after `/packages` refuses the token) is skipped.
- **Deactivate** asks which seat to free. **Free the seat of OLD-ADDRESS** sends the deactivate with this copy's
  `site_url` (the server's deactivate route takes no reason field, so none is sent), freeing the old site's seat. **Only remove the licence from this copy** clears the
  key and token on this site with no server call, so the original keeps its seat. In WP-CLI, `deactivate` refuses on
  a changed address and prints both addresses; add `--release-old` or `--local-only`. In code,
  `Client::deactivate( Licence::RELEASE_OLD )` or `Client::deactivate( Licence::LOCAL_ONLY )`;
  `Client::address_changed()` and `Client::stored_site()` tell you when to ask.
- Nothing is changed on a single mismatch from cron, WP-CLI or REST: the mismatch only holds actions back, so a host
  whose address flips is back to normal on its next matching request. When the server still matches the new address
  to this site's activation (its site key ignores the scheme and a leading `www.`, so `http` to `https` matches), the
  next signed validate answer stores the new address and the site is no longer treated as a copy. A site that moved to
  another domain frees the old seat with **Free the seat of OLD-ADDRESS**, then activates again.
- Copy detection starts with the first signed answer from this SDK version, normally the next daily check. Until then
  a site that updated from an older SDK has a token but no stored address, so a copy can't be told apart yet: its
  uninstall sends no deactivate (the seat stays taken; the owner frees it in their account), and **Deactivate** asks
  as on a changed address. The screen says the address was not recorded and offers **Free the seat the licence was
  activated on** and **Only remove the licence from this copy**; WP-CLI prints `activated on: not recorded` and needs
  `--release-old` or `--local-only`. `Client::address_unknown()` tells you when to ask.

#### A staging copy refreshed from the live site

A staging site with an activation of its own that is then refreshed from the live site (its database copied over)
holds the live site's token, and its address may still match the one it was activated on. Its next signed validate
answer names the staging site's own activation, because the server matched the staging address. When that activation
differs from the one stored, the SDK drops the stored token: it belongs to another site, and sending it would free
that site's seat. The same happens on a site restored from a backup taken before it activated again.

- The staging site keeps its paid features and its status: the signed answer still decides access.
- Uninstall and **Deactivate** there send no deactivate, so the live site's seat stays taken.
- The next update download re-activates once with `refresh: true`, which only gives the staging site's own activation
  a new token and never takes a seat. From then on **Deactivate** on the staging site frees its own seat. Before
  that, it only removes the licence from the staging site; the owner frees that seat in their account.
- A signed answer naming the stored activation keeps the token, as before.

Deactivate, `/packages` and the updater's re-activation send `site_url` (`home_url()`); the re-activation also sends
`refresh: true`. The SDK sends no heartbeat.

### Refusals that need the licence owner

- `accessbay_activation_churn_limited` maps `data.request` `none` to "This licence needs the store's approval for a
  new site…", `pending` to "Waiting for the store's approval." and `declined` to "The store declined this site; the
  owner can see why in their account."; any other value reads as `none`.
- Any other `accessbay_*` answer with a 4xx status that the SDK doesn't know shows "The licence server refused this
  request…" and changes nothing else (no backoff, no flag).
- These, `accessbay_seats_exhausted` and `accessbay_activation_ended` show an **Open your account** link (and
  `account:` in WP-CLI) to the refusal's `data.account_url`, only when it is https on your `server_url`'s host and
  port; otherwise the link uses your `account_url` config key, or none.

`refresh: true` only gives the site's active activation a new token. It never takes a seat: a site with no active
activation gets `accessbay_activation_ended` or the usual `accessbay_license_invalid`.

`/activations/deactivate`, `/activations/heartbeat` and `/packages` also accept an optional `site_url`, the address the
site runs at now. When it differs from the activation's site, the server records it for the store owner (the sign of a
copy sharing one token). It is never used to allow or refuse a call; the token alone decides.

When every seat is taken, `/licenses/activate` answers `accessbay_seats_exhausted` with `data.account_url`, the store's
customer account page, sent only when it is an https URL (otherwise `null`). When the site-change policy refuses a new
site, `/licenses/activate` answers `accessbay_activation_churn_limited` instead, with `data.request` (`none`,
`pending` or `declined`; treat any other value as `none`) and `data.account_url`.

What the server signs after a money event: a full refund, a revoke or a lost dispute signs an empty entitlement list, so
`entitled()` turns false. An open dispute keeps the entitlements and stops updates and downloads; a won dispute restores
updates.

**For plugins on WordPress.org:** guideline 5 of the plugin directory doesn't allow locking features a plugin already
ships in its free copy behind a licence. Gate only the code that your paid product adds on `entitled()`, never what the
directory copy contains.

### Uninstall

Deactivating your plugin stops the daily check and keeps the key. To clean up when the plugin is deleted, call the
SDK from your `uninstall.php` with the same config:

```php
<?php
defined( 'WP_UNINSTALL_PLUGIN' ) || exit;

require_once __DIR__ . '/vendor/autoload.php';

\Acme\Vendor\AccessBay\Sdk\Uninstaller::run(
	array(
		'server_url'  => 'https://licences.example.com',
		'product'     => 'acme-pro',
		'public_keys' => array( 'your-kid' => 'base64 public key from your AccessBay install' ),
		'plugin_file' => __DIR__ . '/acme-pro.php',
	)
);
```

`Uninstaller::run()` asks your install to free the site's seat (waiting at most 5 seconds, and carrying on if it
can't; on a site whose address changed it sends nothing, see above), sends the forget request if the site opted in to share its address ([Install statistics](#install-statistics)),
deletes the SDK's options (including the install id and the opt-in) and the daily check, and never blocks the uninstall. Don't also register an uninstall
hook for the SDK.

## Free products

Add `'access' => 'public'` to the config for a plugin anyone may download:

```php
$acme_client = \Acme\Vendor\AccessBay\Sdk\Client::boot(
	array(
		'server_url'  => 'https://licences.example.com',
		'product'     => 'acme-free',
		'public_keys' => array( 'your-kid' => 'base64 public key from your AccessBay install' ),
		'plugin_file' => __FILE__,
		'access'      => 'public',
	)
);
```

In this mode the SDK asks for no key and makes no licence call. `updates_allowed()` is always `true`. An update downloads
through `POST /accessbay/v1/packages/public` with only the product and the channel. Every manifest, signature, size
and SHA-256 check still applies, against your pinned key. The default is `'access' => 'licensed'`.

The product also has to be public on your AccessBay install (set Access to Free download in AccessBay > Products, or run `wp accessbay products update <id> --access=public`). See
[Free products](/guide/free-products/). A store that predates the public route answers the request with an error, so
update the store first. The licence screen shows only the beta switch and the statistics checkbox. With `admin_page`
set to `false` it shows nothing.

## Install statistics

Each site that runs your plugin gets a random install id, and once a day the SDK sends your AccessBay install one small
anonymous ping. It sends the product, your plugin's version, the WordPress and PHP versions, the environment type,
whether the site is a multisite network, the channel and whether the owner opted in. It sends the site address and the
admin email only after the site owner ticks a box on the licence screen. The exact fields are on the
[network calls](/developers/network-calls/#the-install-ping) page, and what your install keeps is on
[Install statistics](/guide/install-statistics/).

**The ping is on by default.** The config key `stats` takes only `true` or `false`:

```php
'stats' => false,
```

A site owner can turn the ping off for every plugin on their site, whatever your config says:

```php
define( 'ACCESSBAY_SDK_NO_STATS', true );
```

Both stop the id and the ping. A site that opted in earlier still sends its one forget request when the owner opts out or when the plugin is deleted. Your code can read and set the owner's choice. Never opt a site
in for them:

```php
$acme_client->stats_opted_in();                       // true when the owner chose to share the address and email
$acme_client->stats_opt_in( true, 'owner@example.com' ); // call only after the owner chose it on your own screen
```

`stats_opt_in( false )` opts out. Passing no email shares the site's own admin email, read when each ping is sent.

`Uninstaller::run()` removes the install id, the update cache and the opt-in. For a site that opted in, it also sends one
`POST /installs/forget` first.

### What you must do as a vendor

- **Tell your customers about the ping.** Name it in your plugin's readme and in the privacy text, list what it sends
  (the fields on the network calls page) and say how to turn it off. If you ship the plugin with `stats` on, your
  privacy text must say so.
- **A build hosted on WordPress.org must set `'stats' => false`.** That site's guideline 7 forbids a plugin calling a
  server without the user's consent. Better still, leave the SDK out of that build, as the release checklist says.
- **Treat the address and email as contact details.** They need the owner's opt-in. Your install doesn't check that
  they belong to the sender.

## Test mode and live mode

A store in test mode issues test licences. A client refuses an answer that doesn't match its own `mode`:

- A client with `'mode' => 'live'` (the default) refuses a test licence.
- A client with `'mode' => 'test'` refuses a live licence.

If you test against a store in test mode, build the plugin with `'mode' => 'test'`. Otherwise activation fails with the
code `abs_mode_mismatch`, and the licence screen says "This is a test licence, and this build of the plugin accepts live
licences only. Enter a live licence key." Ship the live build with `'mode' => 'live'`. See also
[Troubleshooting](/guide/troubleshooting/#activation-fails-with-abs_mode_mismatch).

## Two vendors on one site

A site can run plugins from several vendors, each with its own copy of the SDK. Two things keep the copies apart.

**Your prefix.** Strauss gives your copy its own namespace, class prefix and constant prefix, so `Acme\Vendor\...` and
another vendor's `Zeta\Vendor\...` are different classes to PHP. The SDK defines no global function, constant or class
of its own. The one name Strauss doesn't change is the global `SodiumException` class, which both copies share and which
holds no state.

**Names from the plugin folder.** Everything the SDK registers with WordPress is named from the folder your plugin
lives in, not from your product. The prefix `{p}` is `abs_` followed by the folder name with every run of characters
other than letters and digits turned into `_`, in lower case. When that changed the folder name, a short hash of the
original name follows, so `a-b` and `a_b` stay apart. Two plugins can't share a folder on one site, so two copies never
share a name, whatever `product` each configures.

| What | Name |
|---|---|
| Stored key | option `{p}_key` |
| Licence state | option `{p}_state` |
| Update cache | option `{p}_meta` |
| Request lock | option `{p}_lock` |
| Update channel (beta switch; a network option on multisite) | option `{p}_channel` |
| Install stats | option `{p}_install` |
| Daily check | scheduled event `{p}_recheck` |
| Licence page | `{p}-license` |
| Site Health test | `{p}_license` |
| WP-CLI | `wp {cli_command} license`, left alone with a warning if another copy already registered that name |

The SDK stores no transients and no table, and its options aren't autoloaded.

An unprefixed copy is caught, not trusted. If the SDK's code didn't come from your own plugin folder, because PHP's
autoloader served another plugin's copy, the client turns `unconfigured` and tells the administrator to prefix the SDK.

**Renaming your plugin folder changes `{p}`.** The renamed copy starts with no key and no state, so your customers
must enter their key again. A download from GitHub that adds `-main` to the folder name, or a versioned folder name,
does exactly that. Ship the same folder name in every release.

The SDK's tests build the example plugin twice with different prefixes, load both copies in one process, and check that
they share no names and don't touch each other's options.

## Test on a staging site

Do this before every release, on a WordPress site that isn't your customers'.

1. Build the zip with your release script and install it from **Plugins > Add New > Upload Plugin**. Set the site's
   environment type in `wp-config.php`, for example `define( 'WP_ENVIRONMENT_TYPE', 'staging' );`. The SDK sends the
   environment type with the activation as a hint.
2. Check the Plugins screen. A config error shows as an error notice. If you see one, fix the config key it names and
   stop here.
3. Open the licence page under **Settings** (named after your plugin), paste a test key for your product, and press **Activate**. The
   status should read **Active**, with an **Expires** date, or "No expiry".
4. Run `wp your-command license status`. It prints `status`, `access_until`, `staging` and the masked `key`.
5. Press **Reveal key** and check it shows the key you pasted. Open **Tools > Site Health** and find the licence test:
   it shows the status and expiry and no key.
6. Cut the site's connection to your install, for example with a firewall rule, and run
   `wp your-command license recheck`. It fails with the code `abs_transport`, the status stays as it was, and your
   plugin's `entitled()` checks still pass. Restore the connection and run `recheck` again.
7. Press **Deactivate**. The status returns to **Not activated**.
8. If you run a sandbox install, repeat steps 3 and 4 against it with `'mode' => 'test'`.

Testing on a local server over `http://` works only when the environment type is `local` or `development`.

## Release checklist

Before each release:

- [ ] The release script runs Strauss with your own three prefixes and the `override_autoload` and
  `exclude_from_copy` lines from this guide, and rebuilds the classmap autoloader.
- [ ] No namespace in `vendor-prefixed/` outside your own prefix: `grep -rhE '^namespace ' vendor-prefixed | grep -vF 'Acme\Vendor'` prints nothing (with your prefix in place of `Acme\Vendor`).
- [ ] `server_url`, `product` and `public_keys` are literal values, not read from a filter, a setting or a constant.
- [ ] `public_keys` holds the key id and key that `wp accessbay keys show` prints on your install today.
- [ ] The main plugin file has the `Update URI` header.
- [ ] Your readme and privacy text disclose the daily install ping, unless `stats` is `false` (see
  [Install statistics](#install-statistics)).
- [ ] A build for a store in test mode uses `'mode' => 'test'`, and the build you ship uses `live`.
- [ ] The plugin folder in the zip has the same name as in the last release.
- [ ] Your features check `entitled()`, not `status()`, so a lapse or an outage doesn't switch them off.
- [ ] `uninstall.php` calls `Uninstaller::run()` with the same config, and your plugin doesn't also register an
  uninstall hook for the SDK.
- [ ] Your plugin's privacy text lists the calls on the [network calls](/developers/network-calls/) page.
- [ ] The staging test above passed on the zip you are about to ship.
- [ ] The WordPress.org build, if you have one, has no SDK and no updater: no `Update URI` header other than
  WordPress.org's, no `update_plugins_` and no `upgrader_pre_download`. Check it with
  `grep -rnE 'Update URI:|update_plugins_|upgrader_pre_download|plugin-update-checker|PucFactory|AccessBay.*Sdk' <build folder>`,
  which should print nothing.
