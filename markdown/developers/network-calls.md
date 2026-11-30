---
title: "Network calls"
description: "Every request AccessBay and the AccessBay SDK make over the network, when they make it, and what each one sends."
---
This page lists every HTTP request the code makes in this release, so you can check them and copy the list into your
own privacy text.

**Two kinds of request are usage statistics.** Each is one small anonymous request a day. It carries no licence key,
no site address and no email address, unless the site owner ticks a checkbox to share the address and admin email.
Which one you have depends on the software:

- **AccessBay itself** sends the daily request to the AccessBay update server on wpanchorbay.com, and asks the same
  server for its own updates. See [AccessBay's own calls](#accessbays-own-calls-to-the-update-server).
- **A plugin built with the SDK** can send the same kind of request to the AccessBay install of the vendor who sold
  it. The vendor can turn it off for the plugin, and a site owner can turn it off for every plugin on the site. See
  [The install ping](#the-install-ping).

Nothing else on this page is a usage statistic, an analytics call or a crash report. A site that sets the constants
named in those two sections sends neither request.

There are ten kinds of request:

| Who sends it | Where it goes | Why |
|---|---|---|
| The SDK inside a vendor's plugin | The vendor's own AccessBay install, at the `server_url` the vendor configured | Activate, check and deactivate a licence, and ask for an update package |
| The SDK inside a vendor's plugin | The same install | The daily install ping, and a request to forget the install when an opted-in site uninstalls the plugin |
| The SDK inside a free plugin (`access: 'public'`) | The same install | Ask for a download address without a licence |
| The SDK's updater inside a vendor's plugin | The host in the plugin's `Update URI` header (or the `meta_url` the vendor configured), and the address the install returns for a package | Read the release information and download an update |
| The AccessBay plugin | The AccessBay update server on wpanchorbay.com | Update AccessBay itself, and send its daily install ping |
| The AccessBay plugin | The same WordPress site it runs on | Health checks |
| The AccessBay plugin | The product's update host, only when it is the same WordPress site: after `wp accessbay releases publish`, and in the daily cache health check | Check that `/meta/{slug}/{version}.json` serves the published metadata |
| Action Scheduler, a library bundled in the AccessBay plugin | The same WordPress site it runs on | Start the background job runner |
| The AccessBay plugin | `www.cloudflare.com`, only when an administrator runs a command | Refresh the list of Cloudflare's address ranges |
| The AccessBay plugin | The email provider an administrator added under Settings, Email providers | Send email, check the provider's credentials, send test emails |

Before the AccessBay plugin sends a health check, an email provider request or the Cloudflare request, it looks the host name up through your
server's DNS resolver. Those names are the site's own name, `www.cloudflare.com` and the provider hosts you chose, and your resolver sees them.

The updater's requests are listed in their own section near the end.

## The SDK's calls to your AccessBay install

The SDK is a library a vendor builds into a plugin. These calls come from the licence client in that plugin, to the
address its vendor configured as `server_url`. If the plugin isn't configured correctly, the client is `unconfigured`
and makes no call at all.

Every call in this section is a `POST` with a JSON body to `{server_url}/?rest_route=/accessbay/v1/{route}`. This form works on every
permalink setting. The licence key and the activation token travel in the body or in a header and never in the URL.

Every call sends these headers: `Accept: application/json`, `Content-Type: application/json` and
`User-Agent: {product}; accessbay-sdk/{sdk version}`, where `{product}` is the vendor's product slug. A call waits up
to 10 seconds for an answer (15 at most), follows no redirect and reads at most 1 MiB. The SDK never turns off
certificate checks.

| Call | Route | Fields sent in the body | When |
|---|---|---|---|
| Activate | `licenses/activate` | `license_key`, `product`, `site_url`, `environment`, `plugin_version`, `nonce` | When someone presses **Activate** on the licence screen, runs `wp your-command license activate`, or the vendor's code calls `activate()` |
| Validate | `licenses/validate` | `license_key`, `product`, `site_url`, `plugin_version`, `nonce` | About once a day after a key is stored, when someone runs `wp your-command license recheck`, or when the vendor's code calls `validate()` |
| Deactivate | `activations/deactivate` | `activation_token` | When someone presses **Deactivate**, runs `wp your-command license deactivate`, or deletes the plugin and its `uninstall.php` calls the SDK's `Uninstaller` (this one waits 5 seconds at most) |

What the fields hold:

- `license_key`: the licence key the site owner entered.
- `product`: the vendor's product slug.
- `site_url`: the site's home URL, from WordPress's `home_url()`.
- `environment`: the site's WordPress environment type: `local`, `development`, `staging` or `production`. It is a
  hint, and the server decides for itself whether a site is staging. Activate only.
- `plugin_version`: the `Version` header of your plugin, such as `1.4.2` or `2.0.0-beta.1`. The vendor's install stores
  the last one each activation reported, so the vendor can see which versions run in the wild. It is left out when
  the header is not a plain version string (digits and dots, with an optional `-tag`, at most 32 characters).
- `nonce`: 24 random bytes, written in base64url, made fresh for every request and kept in memory until the answer
  arrives. The server signs it into its answer, which is how the SDK knows the answer belongs to that request.
- `activation_token`: the token the server handed out when the site was activated.

The signed answer carries `expires_at`: the licence's own end as a positive integer in unix seconds, or `null` for a
licence with no expiry. The SDK refuses an answer whose `expires_at` is zero or negative. Servers older than this field
leave it out.

The daily check is a WordPress scheduled event planned for 24 hours after the last one plus a random 0 to 2 hours. It
is planned once a key is stored, and deactivating the plugin removes it. A validate that repeats within 60 seconds of
a good one is answered from the stored result and sends nothing. After a failed validate, the daily check waits
before it tries again, 5 minutes at first and growing to 6 hours, plus up to 20% random extra on each wait but never
more than 6 hours in all. If the server sends a `Retry-After` header, the wait is that long instead, capped at 6 hours,
with no extra. Nothing is sent while it waits, unless someone forces a check with `recheck`.

The licence calls send no list of plugins, no WordPress or PHP version, no user names and no email addresses. The SDK
doesn't call the server's heartbeat route. The only other requests it sends are the update calls
[further down](#the-sdks-updater), the free-product download call below and the install ping below.

### The free-product download call

A plugin whose vendor set `'access' => 'public'` has no licence, so it makes none of the licence calls above. When an
update is installed it sends one `POST {server_url}/?rest_route=/accessbay/v1/packages/public` with a JSON body holding
only `product` and `channel`, which is always sent, stable or beta. It sends no key, no site URL and no activation token. The answer is the
same signed package description as for a licensed product, and every size, hash and signature check still applies. See
[Free products](/guide/free-products/).

### The install ping

Unless the vendor turned statistics off, each copy of the SDK sends one request a day to the vendor's install:
`POST {server_url}/?rest_route=/accessbay/v1/installs/ping`. It goes out on the SDK's existing daily check, so it is
sent at most once a day, waits 5 seconds at most, and is never retried before the next day. A failure is ignored. The
body is JSON of at most 2 KiB.

Always sent:

- `product`: the vendor's product slug.
- `install_id`: a random 22-character id the SDK made for this install and keeps in the option `{p}_install`. It is not
  derived from the site's address. If the site is cloned to another address, the copy gets a new id.
- `version`: the plugin's `Version` header.
- `wp` and `php`: the WordPress and PHP versions.
- `environment`: `local`, `development`, `staging` or `production`.
- `multisite`: `true` or `false`.
- `channel`: `stable` or `beta`.
- `opt_in`: `true` or `false`, whether the site owner agreed to share contact details.

Sent only while `opt_in` is `true`:

- `site_url`: the site's home URL.
- `admin_email`: the site's administrator email address.

The request carries the SDK's own `User-Agent` (`{product}; accessbay-sdk/{sdk version}`), not WordPress's default one,
which would put the site's address in the header. The receiving server stores the result without an IP address. See
[Install statistics](/guide/install-statistics/) for what it keeps and for how long.

The site owner ticks the opt-in on the plugin's licence screen, in a checkbox called "Share this site's address and
admin email with the plugin's author". It is unticked until they tick it. Unticking it sends one new ping at once
with `opt_in` set to `false`, which tells the server to clear the two contact fields.

**Turning it off.** A vendor turns it off for their plugin with `'stats' => false` in the SDK config. A site owner
turns it off for every plugin on the site by adding this to `wp-config.php`:

```php
define( 'ACCESSBAY_SDK_NO_STATS', true );
```

With either one set, the SDK makes no id and sends no ping. A site that opted in earlier still sends its one forget request when the owner opts out or when the plugin is deleted.

When an opted-in site deletes the plugin, the uninstaller sends one more request, `POST
{server_url}/?rest_route=/accessbay/v1/installs/forget`, with only `product` and `install_id`, to remove the install's
row. It waits 5 seconds at most and the uninstall carries on if it fails. The uninstaller also deletes everything
this copy stored on the site (the key, the licence state, the update cache, the beta channel, the install id and the
opt-in) and its daily recheck, whether or not it was opted in.

## The AccessBay plugin's health checks

AccessBay checks its own setup with requests to **the site it runs on**. These requests reach only the site's own
scheme, host and port, follow no redirect, wait 5 seconds at most and read at most 64 KB. They go through the site's
public address, so a cache or CDN in front of the site sees them, which is what the checks look for. The cache check
doesn't send its requests when the site's name points at a private address, and reports the result as unverified.

| Check | Request | Sent |
|---|---|---|
| Cache in front of the site | Two `GET` requests, 2 seconds apart, to the site's `accessbay/v1/health/cache-canary` route | The headers `Accept: application/json` and `User-Agent: AccessBay`. No body. |
| Secret key file not reachable from the web | One `GET` to the secret key file's own address on the site, to see whether the web server serves it. It is not sent when the site's name points at a private address. | No body. |
| File storage not reachable from the web | One `GET` to the same canary route, then, after AccessBay writes a short-lived test file into its storage directory, one `GET` for each public address that file could be served from. AccessBay deletes the file afterwards. | The same headers. No body. |

Each check is due once a day. A due check runs at the end of an administrator's request, a WP-Cron request or a WP-CLI
command, or after a visitor's response has already gone out. `wp accessbay health` runs every check now.

## The update metadata check

After `wp accessbay releases publish` publishes a release, and in the health check **Caches in front of your site**
(once a day, and when you run `wp accessbay health`), AccessBay fetches
`https://{update host}/meta/{product slug}/{version}.json` and compares each answer with the metadata it stored. The
health check uses the newest published release of one product; with no published release it sends nothing.

It sends up to four `GET` requests, waiting two seconds after the first: two with the usual `Accept-Encoding` header of
the server's HTTP library, one with `Accept-Encoding: gzip` and one with `Accept-Encoding: identity`. It stops at the
first answer that differs or fails. The update host is the product's Update URI host, or else the site's own host. A
request only reaches the site's own scheme, host and port, follows no redirect, waits 5 seconds at most and reads at most
64 KB. It sends the header `Accept: application/json` and no body. If the update host is any other host, nothing is sent,
and the publish command warns that the check was not verified.

## The background job runner

AccessBay runs its recurring jobs through Action Scheduler, a library that ships inside the plugin. When anyone
loads a WordPress admin page, or the site receives an `admin-ajax.php` request, and a job is due, Action Scheduler
starts its queue runner with one request, at most once a minute. The request is a `POST`, sent without waiting for an answer, to **your own site's**
`admin-ajax.php`. It carries the action name `as_async_request_queue_runner`, a WordPress nonce and the cookies of the
request that triggered it, including that user's login cookies if they are logged in. Action Scheduler doesn't check the
certificate on this request by default. It carries no licence key or other licence data, and it never leaves your site.

## The Cloudflare address ranges

AccessBay ships with a list of Cloudflare's address ranges. It never refreshes the list by itself. When an
administrator runs `wp accessbay proxies refresh`, it sends two `GET` requests: `https://www.cloudflare.com/ips-v4` and
`https://www.cloudflare.com/ips-v6`. Each carries the header `User-Agent: AccessBay` and nothing from your site.
Cloudflare sees the address of your server, as any web server would. AccessBay keeps the previous list if an answer is
empty or malformed.

## Email provider requests

By default AccessBay sends its email through WordPress's own `wp_mail()` and makes no request of its own for it. The
requests below happen only after an administrator adds a provider under AccessBay > Settings > Email providers
([Email setup](/guide/email/)). Each goes to the host of that provider and nowhere else. The API providers are reached over HTTPS only.

| Provider | Hosts |
|---|---|
| Brevo | `api.brevo.com` |
| Resend | `api.resend.com` |
| Postmark | `api.postmarkapp.com` |
| SMTP2GO | `api.smtp2go.com`, or `us-api.smtp2go.com`, `eu-api.smtp2go.com`, `au-api.smtp2go.com` |
| ZeptoMail | `cpaas.zoho.com` by default, or `cpaas.zoho.eu`, `api.zeptomail.com`, `api.zeptomail.eu` |
| Mailgun | `api.mailgun.net`, or `api.eu.mailgun.net` |
| Twilio SendGrid | `api.sendgrid.com`, or `api.eu.sendgrid.com` |
| SMTP | The mail server host and port the administrator typed in |

AccessBay makes these requests:

- **Sending an email.** One request per attempt, when AccessBay sends an email through that provider. It carries the
  recipient, sender, subject and body of that email, and the provider's key or login.
- **Test connection.** A check of the key or login. ZeptoMail and SMTP2GO can't check without sending, so for them it
  sends a short test email to the administrator's own address.
- **Hourly credential check.** Once an hour for each enabled provider that can check its credentials without sending.
  Providers that can't are judged from their real sends.
- **Send test email.** One short email to an address the administrator types, through the provider they pick.
- **Daily test email.** Only if the administrator turned on **Send a daily test email**. One short email through each
  provider once a day.

Webhooks mostly come in: a provider calls your site's webhook URL to report what happened to an email, and AccessBay
sends nothing back. Brevo is the exception. When an administrator connects, reconnects or disconnects a Brevo provider,
or deletes one, AccessBay calls `api.brevo.com/v3/webhooks` to create, update or remove the webhook that points at your
site. That call carries your Brevo API key, the webhook's address and a bearer token that Brevo sends back with each
event. A provider's host only learns what an email carries and the address of your server.

## AccessBay's own calls to the update server

The AccessBay plugin you download from wpanchorbay.com updates itself. It does this with the same SDK that vendors use,
set up as a free product: no licence, no key. It sends three kinds of request, all to the AccessBay update server on
`wpanchorbay.com`, and nowhere else.

| Call | Sent | When |
|---|---|---|
| Read the release information | `GET https://wpanchorbay.com/meta/accessbay/latest.json`. No key, no site URL, no body. | Inside WordPress's own update check (twice a day, and when someone opens the Plugins screen) |
| Ask for the package, then download it | `POST /accessbay/v1/packages/public` with only the product and channel, then a plain `GET` of the one-use address it returns | When an update is installed |
| The daily install ping | `POST /accessbay/v1/installs/ping`, the same request as [The install ping](#the-install-ping) above, with `product` set to `accessbay` | Once a day, on the SDK's daily event |

The ping carries the AccessBay, WordPress and PHP versions, the environment type, whether the site is a multisite
network and the update channel, plus the random install id. It carries no site address and no email address, unless an
administrator ticks **Share this site's address and admin email with WPAnchorBay** under Settings > Plugin. That box is
unticked by default. Ticking it adds the two contact fields to the daily ping. Unticking it sends one new ping at once
that clears them.

**Turning it off.** Add this to `wp-config.php` to stop the ping and keep the updates:

```php
define( 'ACCESSBAY_SDK_NO_STATS', true );
```

To stop the updates and the ping both, add this instead:

```php
define( 'ACCESSBAY_DISABLE_SELF_UPDATE', true );
```

AccessBay also makes neither request when its plugin folder contains a `.git` folder, which is what a checkout from
source has. Deleting AccessBay always runs the SDK's cleanup, whether or not you chose to delete your data: it removes
the install id, the update cache and the opt-in. If the site had opted in to share its address, it first asks the
update server to forget the install.

See [Self-update of AccessBay](/guide/self-update/) for what it means for your site, and
[Install statistics](/guide/install-statistics/) for what the server keeps.

## Not network calls of AccessBay

- **Email through `wp_mail`.** The default provider, WordPress (`wp_mail`), hands the message to WordPress's own
  `wp_mail()`, so whichever SMTP or mail service your site is set up to use carries it. What that service receives is
  between your site and that service.
- **WordPress itself.** Requests made by WordPress core or by other plugins, such as update checks for WordPress and
  for plugins hosted on WordPress.org, aren't made by AccessBay or the SDK.

## The SDK's updater

The updater is part of the SDK. It hooks WordPress's own plugin update check for the host in the plugin's `Update URI`
header, so it has no timer of its own: the first two calls below happen inside WordPress's update check (twice a day,
and when someone opens the Plugins screen), and the rest when an update is installed, by hand or automatically. If the
site disallows file changes (`DISALLOW_FILE_MODS`), the install steps send nothing.

| Call | Where | Sent | When |
|---|---|---|---|
| Read the release information | `GET {meta_url}{product}/latest.json`. `meta_url` defaults to `https://{host of the plugin's Update URI}/meta/`. | No key, no site URL and no body. When the site's owner opted in to beta (see [Release channels](#release-channels)) the file is `latest-beta.json`. The headers `Accept: application/json` and `User-Agent: {product}; accessbay-sdk/{sdk version}`. It waits 10 seconds at most, follows no redirect and reads at most 64 KiB. | Inside the update check, unless a failed read (no answer, a 429 or a 5xx) is still being waited out |
| Check the licence first | The Validate call above | As above | Before that read, if the last verified answer is more than 12 hours old and the SDK isn't waiting after a failure |
| Ask for the package | `POST {server_url}/?rest_route=/accessbay/v1/packages` on your AccessBay install | The header `X-AccessBay-Activation` with the activation token, and the same `Accept`, `Content-Type` and `User-Agent` headers as the other calls. No body, except `{"channel":"beta"}` when the site's owner opted in to beta. It waits 10 seconds at most and follows no redirect. | When an update is installed, and only if the licence allows updates |
| Activate again, then ask once more | The Activate call above, then the previous call again | As above | Only when the server answers 403 to the token while the site believes it is activated, which is what a token replaced by a second activation looks like. At most once per install attempt. |
| Download the package | The address your install returns, which must be `https` (plain `http` only for a local host when the site's environment type is `local` or `development`) | A plain `GET` made with WordPress's safe HTTP client. It sends only the header `User-Agent: {product}; accessbay-sdk/{sdk version}`, not WordPress's default one, so no site URL goes to the package host. It stops reading after the signed size plus one byte and waits 5 minutes at most. The host may differ from your install, such as file storage. | Straight after the package request |

In a free plugin (`access: 'public'`) there is no licence check before the read and no activation token. The package
request is the `packages/public` call described [above](#the-free-product-download-call), and the "activate again"
row never applies.

### How a download is recorded

Every package that is actually served writes one row to the download log: the time, the product, the release and
version, the licence, the customer, the activation (the site) when the SDK asked, the full IP address, the user agent
and a **source**. The row is written when the one-use address is spent, so asking for the address writes nothing, a
refused or expired address writes nothing, and a retry of the same address writes no second row. The row keeps the
product name, the licence's last four characters and the version as they were at download time. A failed log write
raises the alert `download_log_failed` and never stops the download. The source says which door the address came through:

| Source | Meaning |
| --- | --- |
| `sdk_update` | The SDK's update check, with or without a licence (`/packages` and `/packages/public` with JSON). |
| `portal` | A customer's download from the customer portal. |
| `woo_my_account` | A download from the WooCommerce My Account page. |
| `direct_link` | A one-use address with no other context, such as the website's Download button (a form post to `/packages/public`). It is also the value for anything that can't be told: the source is never empty. |

The daily counter per release and source is separate and unchanged. How long rows are kept is the **Download log
retention** setting.

The update row WordPress shows carries only a placeholder for the package, the address of the SDK's own `packages`
route. It is never fetched. The SDK swaps it for the real, one-use address when the install starts, because that address
expires after 60 seconds.

The SDK checks the downloaded file against a signed SHA-256 and size before WordPress unpacks it, and discards it on any
mismatch. While the licence is suspended, revoked or has lapsed without update rights, the update is not offered at all
(the licence screen says why), no package request or download happens, and automatic updates for that plugin stop.
The update is offered again on the next check once the licence allows it.

### Release channels

A site gets stable releases unless its owner opts in to beta. The owner sets the constant `{PREFIX}_CHANNEL` to `beta`
(in `wp-config.php`), or the option `{prefix}_channel` to `beta`, where the prefix is the copy's `abs_…` prefix. The
constant wins over the option, and any other value means stable. Opted in, the SDK reads `latest-beta.json` instead of
`latest.json` (the channel is the document's name, not a query value) and adds `{"channel":"beta"}` to the package
request. Your AccessBay install answers with a beta release only when it offers the beta channel
(an add-on such as AccessBay Pro must add it through the `accessbay/delivery/release_channels` filter) and the product
has a live beta release; a request for `latest.json`, or any request sent to an install that does not offer beta,
always gets the newest stable release. A site on beta is also offered a stable release that is newer than the newest beta.

## Check it yourself

In this release, the SDK sends its requests from one file, `src/Http.php`: the licence calls, the package request, the
install ping and the forget request through `wp_remote_post()`, the release information through `wp_remote_get()` and the package download through
`wp_safe_remote_get()`. AccessBay's own copy of the SDK, `plugins/accessbay/vendor-prefixed/wpanchorbay/accessbay-sdk/src/Http.php`, makes the plugin's self-update calls. In the AccessBay plugin's own code, the one class that sends a request is
`WpPinnedTransport`, behind `SafeHttpClient`, and the email provider drivers use it. The SMTP provider connects to its
mail server through PHPMailer instead. A search for `wp_remote_` and `wp_safe_remote_` in the SDK's `src/` folder and
the plugin's `src/` folder finds those two places. The bundled job runner sends
one more request. To find it, search `vendor-prefixed/woocommerce/action-scheduler` for `wp_remote_post`.
