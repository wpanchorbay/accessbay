---
title: "REST conventions"
description: "The rules every AccessBay REST route follows, including authentication, errors, retries, rate limits and headers."
---
## Namespace

Every route lives under `accessbay/v1`:

```text
https://example.com/wp-json/accessbay/v1/…
```

With plain permalinks, use `https://example.com/?rest_route=/accessbay/v1/…`. The [API reference](/api/) lists every
route with its parameters and answers, generated from the same route registry the plugin uses.

## Who may call a route

Each route is one of three kinds.

| Kind | Who | How it authenticates |
|---|---|---|
| Admin | A logged-in WordPress user with the route's capability | The login cookie plus a `wp_rest` nonce in the `X-WP-Nonce` header, on every method |
| Public | Anyone | Nothing; rate limited |
| API | Machines, such as your own servers | Scoped API keys: coming in a later release. No API route exists yet |

For admin routes:

- Without a nonce, WordPress treats the request as anonymous: `401 accessbay_unauthenticated`.
- A nonce in the `_wpnonce` query parameter doesn't count: `403 accessbay_invalid_nonce`.
- Application Passwords are refused: `403 accessbay_application_password_refused`.
- A user without the route's capability gets `403 accessbay_forbidden`.

## Portal session routes

The customer portal page asks two routes who is signed in. A visitor who is signed out gets `200`, not `401`, so the
page makes no failing request.

- `POST /accessbay/v1/portal/bootstrap` reads the portal session cookie. With a live session it answers `200` with
  `scope` (`type` and `id`) and `csrf_token`. With none it still answers `200`, with `scope` and `csrf_token` both
  `null`. It also returns `account_login`, which is `true` when the browser holds a valid WordPress login cookie.
- `POST /accessbay/v1/portal/account-session` starts a portal session for the logged-in WordPress account. It needs a
  `wp_rest` nonce in `X-WP-Nonce`. If no AccessBay customer is linked to that account, it answers `200` with `scope`
  and `csrf_token` both `null` and starts no session. It no longer answers `401 accessbay_portal_session_required`.
  Without a login or a valid nonce it still answers `401 accessbay_portal_login_required`.

Check that `scope` is not `null` before you use the session. For a session of type `order`, `scope.id` is AccessBay's
order id, never the WooCommerce order id.

## Portal licence list and thank-you poll

- `POST /accessbay/v1/portal/licenses` returns each licence with its `activations` (the sites on it, as the licence
  detail route gives them), so the portal makes one call per page load, not one per licence. Its rate limits did not
  change. The portal page's boot data carries `storeUrl`, the store's home address, for the "buy again" link on an
  expired licence.
- `POST /accessbay/v1/woo/thank-you` answers `accessbay_order_id` for every mirrored order, a `failed` answer with
  `reason: license_partly_ended` (some licences ended, the rest work) that carries `order_token`, and the state
  `not_required` for a paid order AccessBay holds no licence for because its lines were licensed outside AccessBay. See
  the thank-you island architecture note for how the island uses each.
- A download refused for a release advisory answers `403 accessbay_release_blocked`, or `409
  accessbay_release_ack_required` when the request has no acknowledgement of the advisory's current revision. Both carry
  `data.advisory`. The acknowledgement is the string `<advisory id>@<revision>`.

## Errors

Errors use WordPress's shape:

```json
{
  "code": "accessbay_rate_limited",
  "message": "Too many requests. Wait and try again.",
  "data": { "status": 429 }
}
```

Match on `code`, never on `message`, which is translated. Codes are AccessBay's own (below) or WordPress core's,
such as `rest_invalid_param`, `rest_no_route` and `rest_cookie_invalid_nonce`. Parameters are validated before
authorisation, so an invalid parameter answers `400 rest_invalid_param` even to a caller who may not use the route.

Some codes add fields to `data` beside `status`, for example `data.activation` on `accessbay_activation_ended` and
`data.account_url` on `accessbay_seats_exhausted`. In `openapi.yaml` the error response of a route that has them is
the shared `Error` schema combined (`allOf`) with the fields' own typed schema, so a generated client reads them as
typed. The fields are optional in the schema, because other codes on the same status leave them out: read a field
only for the `code` whose description names it. Never rely on a `data` field the document does not list.

| Code | Status | Meaning |
|---|---|---|
| `accessbay_credential_in_url` | 400 | A credential (`key`, `license_key`, `token`, `api_key`) was sent in the query string |
| `accessbay_envelope_refused` | 400 | `?_envelope=` is not supported |
| `accessbay_method_override_refused` | 400 | `?_method=` and `X-HTTP-Method-Override` are not supported |
| `accessbay_unauthenticated` | 401 | No logged-in user |
| `accessbay_api_key_invalid` | 401 | The API key is missing or not valid |
| `accessbay_application_password_refused` | 403 | Application Passwords can't call AccessBay routes |
| `accessbay_invalid_nonce` | 403 | The `X-WP-Nonce` header is missing or not valid |
| `accessbay_forbidden` | 403 | The user lacks the route's capability |
| `accessbay_method_not_allowed` | 405 | The path exists but not with this method; the `Allow` header lists the methods it takes |
| `accessbay_rate_limited` | 429 | Too many requests; wait for the seconds in `Retry-After` |
| `accessbay_internal_error` | 500 | An unexpected failure; it is logged on the site |
| `accessbay_temporarily_unavailable` | 503 | Something AccessBay depends on is unavailable; try again later |

## Retrying

`503 accessbay_temporarily_unavailable` always means "try again later". It never means a key, licence or request is
invalid, so a client must not act on it as if it did (for example, by deactivating a licence). AccessBay answers it
when a health check has switched a feature off, when the site secret is missing in live mode or can't be read, and when
the rate limiter can't count. When the answer has a `Retry-After` header, wait that many seconds before retrying;
otherwise back off.

## Rate limits

Public routes are limited per client address and across the whole site (the health ping, for example, takes 60
requests a minute per client and 6000 a minute in total). Over a limit, the answer is `429 accessbay_rate_limited`
with `Retry-After` in seconds.

Limits count per client address. Behind a reverse proxy or CDN, AccessBay reads forwarding headers only from proxies you
trust (the `trusted_proxies` and `cloudflare_proxies` settings). Until you set them, every visitor arriving through the
proxy shares the proxy's address.

## Audit trail

AccessBay Free writes one row to the `{prefix}accessbay_audit` table for each audited action, such as a revealed key,
an admin change to a licence, a refund or a settings save. AccessBay Pro writes its actions to the same table. Each row
has the time, the WordPress user (none for the system), the action name, the subject type and id, and a JSON
`context` with references, never secrets.

Two columns say where the action came from:

- `channel` is how the request reached AccessBay: `rest`, `cli` or `system`. In 1.0 a WP-CLI command records
  `cli`, and a WP-Cron run records `system`. Background work records `system` whichever request carries it: every
  Action Scheduler job callback (`accessbay/jobs/{name}`) and the on-traffic poller pass that runs at the end of a
  web request run inside an `ExecutionChannel` scope for `Channel::System`, so a job started from WP-CLI still
  records `system`, and the surrounding `cli` scope is back when it ends. Everything else records `rest`, including
  admin screens and checkout.
  Rows written before this column existed read `rest`. `ability-stdio` and `ability-http` are reserved for a later
  release and are never written in 1.0.
- `connection` is the id of the connection that ran the action, or `NULL`. In 1.0 it is always `NULL`.

Both columns are indexed together with `created_at`, so a filter on one of them reads only the matching rows:

```sql
SELECT created_at, action, subject_type, subject_id
FROM wp_accessbay_audit
WHERE channel = 'cli'
ORDER BY created_at DESC
LIMIT 50;
```

A `channel` or `connection` key in an action's `context` always carries the same value as the column, so a caller
cannot record a different one there. AccessBay > Activity > Audit shows the audit trail, and `GET /accessbay/v1/admin/activity/audit` lists it; see
[Activity log routes](#activity-log-routes). Both need the `accessbay_view_activity` capability.

When AccessBay sets back a change made in WooCommerce to a product it manages (see
[WooCommerce products managed from AccessBay](/guide/woocommerce/)), it writes one `woo_managed.edit_restored` row with
subject type `product` and the AccessBay product id. Its `context` holds `woo_id` (the WooCommerce product or
variation), `woo_channel` (`admin` for the product screen, quick and bulk edit, `rest` for the WooCommerce REST API,
`import` for a CSV import), `fields` (the field names set back, `meta` for AccessBay's own meta keys), and `attempted`
and `restored` with the price and status values only. The daily drift check raises the operator alert
`woo_managed_drift`.

## Methods

- A path that exists but doesn't take the method answers `405` with an `Allow` header.
- `HEAD` works wherever `GET` does.
- Batch requests (`/batch/v1`) are refused for every AccessBay route.

## Headers

Every answer, errors included, sends `Cache-Control: no-store, private` and `Vary: Cookie`, and no
`Access-Control-*` headers: no AccessBay route is meant to be called from a browser on another site. JSONP is off.

## How a route is described

AccessBay Free and Pro declare each route once, as a route definition: its path and method, who may call it, its
parameters and the JSON schema of its answer. The plugin registers the route from that definition, and the
[API reference](/api/) is generated from the same one, so the two cannot differ.

- **Parameters.** Path parameters are the `{name}` segments. The others are query parameters on a `GET` and fields of
  the JSON body otherwise. One shared piece of code turns them into the request schemas, so every description of a
  route reads its parameters the same way.
- **Response schema.** Every route declares the schema of its answer, and the API reference shows it. A test calls each
  read route of the admin API with seeded data and checks the real answer against that schema, so a schema that
  drifts from the code fails the build.
- **Personal data (`pii`).** A route definition has a `pii` flag, false unless set. It marks a route whose answer can
  carry a person's or a customer's value: an email address or recipient, a provider error, a webhook URL, a setting's
  value. A route that returns customer data (`customer_data`, which only means it answers a `POST`) always has `pii`.
  The flag changes no answer and no caching. A lint runs in the plugin's test suite: an admin route whose schema has a
  property named like an email, recipient, URL, subject, name, note, reason, error, message, detail, IP address or
  user agent, or an object with no declared properties, must be flagged `pii` or carry a written exemption. Route
  titles and descriptions are linted too: none may hold a secret, a customer value or an internal path.
- **Reserved names.** AccessBay reserves the `accessbay/` ability namespace and the category slugs
  `accessbay-catalog`, `accessbay-licensing`, `accessbay-orders`, `accessbay-delivery`, `accessbay-mail` and
  `accessbay-store` for a later release. They are only held: AccessBay registers no WordPress ability and no ability
  category today, so there is nothing to call.

## Filtering list routes

The admin screens that list things (products, orders, licences, activations, the email log and the site mail log)
read their rows from list routes. These routes take a `POST` with a JSON body, like every admin route (see "Who may
call a route" above). All body fields are optional.

| Route | Filters that take several values | Other body fields |
|---|---|---|
| `/accessbay/v1/products/list` | `status`: `draft`, `active`, `archived` | `before_id`, `limit` |
| `/accessbay/v1/orders/search` | `source`: `woocommerce`, `native`, `manual`, `api`; `payment_status`: `pending`, `paid`, `partially_refunded`, `refunded`, `charged_back`, `cancelled`; `fulfilment_status`: `unfulfilled`, `partially_fulfilled`, `fulfilled`, `partially_revoked`, `revoked`, `not_required` | `q` (up to 191 characters), `page`, `limit` |
| `/accessbay/v1/licenses/search` | `status`: `unstarted`, `active`, `expired`, `void`, `suspended`, `revoked`; `mode`: `test`, `live`; `key_origin`: `generated`, `imported` | `product_id`, `customer_id`, `license_key`, `before_id`, `limit` |
| `/accessbay/v1/activations/search` | `state`: `live`, `deactivated` | `staging` (true or false), `page`, `limit` |
| `/accessbay/v1/admin/outbox/list` | `status`: `queued`, `held`, `accepted`, `suppressed`, `failed`, `cancelled`, `bounced`; `delivery`: `deferred`, `delivered`, `bounced`, `complained` | `provider_id`, `before_id`, `limit` |
| `/accessbay/v1/admin/mail/site-log` | `result`: `sent`, `failed` | `recipient` (up to 190 characters), `before_id`, `limit` |

`limit` is at most 100. The [API reference](/api/) has the full list of fields and answers for each route.

## Activity log routes

The Activity screen reads three logs, `requests` (every call to a licensing route), `downloads` (every package
download) and `audit` (who changed what), through two `GET` routes. Both are in AccessBay Free and Pro and need the
`accessbay_view_activity` capability, which administrators hold by default; no other role has it until you grant it
(the shop manager does not). The rows carry each visitor's full IP address, so give the capability only to people who
may see it. Every list page and every export part writes an audit row (who, which log, the filters, the row count and,
for an export, whether more rows remained).

| Route | Answers |
|---|---|
| `GET /accessbay/v1/admin/activity/{log}` | `{ "rows": [...], "next_cursor": "..." or null }`, newest first (by time, then id) |
| `GET /accessbay/v1/admin/activity/{log}/export` | One CSV part (below) |

**Filters** (query string, all optional): `licence`, `customer`, `product` and `site` (the activation) take a numeric
id; `ip` takes one IPv4 or IPv6 address and matches exactly; `from` and `to` take `2026-11-01`, `2026-11-01T08:30` or
`2026-11-01 08:30:15`, optionally with `Z` or an offset such as `+06:00`, read as UTC otherwise (a bare `to` date covers
that whole day). `requests` and `downloads` carry every filter; the `audit` log carries none of the record filters, so
only `from` and `to` apply there. A filter the log does not carry answers `422 accessbay_activity_filter_not_carried`
rather than an empty list. A value that is not an address or a date, or a `from` after `to`, answers
`400 accessbay_activity_filter_invalid`. The `ip` filter matches the address stored with the row: rows written before
1.0.0 hold a shortened address and do not match a full one.

**Pages:** `limit` is 1 to 200 (default 50). When `next_cursor` is not null, send it back as `cursor` with the same
filters for the next page. A cursor is opaque; one AccessBay did not issue answers `400 accessbay_activity_cursor_invalid`.

**Export:** takes the same filters, `limit` (1 to 10,000, default 10,000) and `cursor`. Each call returns one part of
the file: rows are read 1,000 at a time and a part ends early once it passes 8 MB. Only rows inside the log's retention
period are exported (the retention settings are under Settings; 0 keeps everything). When more rows match, the response
header `X-AccessBay-Export-Next` holds the `cursor` for the next call and is absent on the last part;
`X-AccessBay-Export-Rows` is the part's row count. Only the first part starts with the header row, so the parts
joined in order are one valid file. There is no total cap, no file kept on the server and no background job.

The CSV follows RFC 4180 (comma, CRLF line ends, quotes doubled), is UTF-8 without a byte order mark (the Activity
screen adds one for spreadsheets), and its column names are fixed English: `time_utc` is `YYYY-MM-DD HH:MM:SS` in UTC.
A cell that starts with `=`, `+`, `-`, `@`, a tab or a carriage return gets a leading `'` so a spreadsheet does not run
it as a formula. The response is sent as `text/csv; charset=utf-8` with `Content-Disposition: attachment`,
`Cache-Control: no-store` and `X-Content-Type-Options: nosniff`.

No response carries a stored secret: the request log's key digits and any token are never selected, and the audit
detail is masked again on the way out.

## Save settings

`POST /accessbay/v1/admin/settings/{section}` with `{ "values": { "<key>": <value> } }` changes the settings of one
section, all or nothing; the route needs `manage_accessbay_settings` and the REST nonce. `values` is required and must
be an object with at least one setting. Without it the save is refused and nothing changes, with no audit entry:

- `values` missing answers `400 rest_missing_callback_param`, and `values` that is `null`, a string or a list answers
  `400 rest_invalid_param`.
- `values` that is an empty object (`{}`) answers `400 accessbay_setting_invalid` with no `data.fields`.
- A refused value answers `400 accessbay_setting_invalid` with each refused key in `data.fields`.

## Mark a site as staging

`POST /accessbay/v1/licenses/{id}/activations/{activation_id}/staging` with `{ "staging": true }` marks a live site
of a licence as staging; `{ "staging": false }` removes the mark. `{id}` is the licence's id and `{activation_id}` the
site's. The route needs `manage_accessbay_orders` and the REST nonce, like every admin write. It answers
`{ "changed": true, "is_staging": true }`, or `changed: false` for a repeat that changes nothing. Refusals answer `409` with one of
`accessbay_staging_limit_reached`, `accessbay_staging_not_offered` (the licence gives no free staging),
`accessbay_staging_no_seat` (no seat free to unmark) or `accessbay_staging_detected` (AccessBay detected the address
as staging), and `404` with `accessbay_activation_not_found` for a site that is not a live site of that licence.
Activation rows carry `staging_marked` (staff set the mark) and `staging_limit` (the licence's free-staging limit,
the same number the licence detail gives as `staging_activations_max`). The mark follows the site, not one
activation: when a marked site is deactivated and activated again on the same licence (same site address), the new
activation comes back with `staging_marked: true` and no seat while the licence is under its free-staging limit; with
the limit full it takes a seat and the mark is dropped.

Each filter in the first column accepts one value, a comma-separated string or an array:

```json
{ "status": "active,draft", "limit": 25 }
```

```json
{ "status": ["active", "draft"], "limit": 25 }
```

Both bodies ask for products that are active or draft. The rules:

- Values inside one filter are alternatives (OR). A row matches when it has any of them.
- Different filters combine (AND). This body asks for orders that are paid or partly refunded, and also not yet
  fulfilled:

  ```json
  {
    "payment_status": ["paid", "partially_refunded"],
    "fulfilment_status": "unfulfilled"
  }
  ```

- A single value works as it always did. An empty string, an empty array or `null` means no filter.
- Spaces around a value are removed and a repeated value counts once.
- An unknown value answers `400 rest_invalid_param`, so a typo never turns into "no filter" silently.
- A list longer than the number of allowed values is refused.

## Adopt a WooCommerce product

Two admin routes hand a hand-mapped WooCommerce product over to AccessBay. Both need
`manage_accessbay` and WooCommerce's `edit_product` on the WooCommerce product, and the REST nonce. A `product_id`
that is a variation, another post type or no post answers `404 accessbay_woo_product_not_found` before the
`edit_product` check, so the answer never says which ids exist.

`POST /accessbay/v1/woo-mappings/adopt/preview` with `{ "product_id": 123 }` (the WooCommerce product) writes
nothing. It answers the plan: `woo_product_id`, `woo_type`, `converts_to_variable`, `product` (the AccessBay product's
`id`, and its `name` and `status` as `{ "woo": …, "accessbay": … }`), `currency`, `tiers` (one row per connected
price: `price_id`, `woo_id`, `entity`, and `name`, `price`, `regular`, `sale` as WooCommerce and AccessBay values in
minor units, plus `sale_from`, `sale_to` and `woo_purchasable`), `added` (sellable AccessBay prices that get a new
variation), `untouched` (variation ids left as they are), `choices`, `notes` and `plan_hash`.

- `choices.keep_woo`: `refusal` (a code, or `null` when the choice can be applied), `catalog_changes` and
  `native_price_changes` (the AccessBay price is edited, so AccessBay's own checkout charges the new amount too).
- `choices.use_accessbay`: `refusal` and `woo_price_changes`.
- `notes`: any of `sale_dates_cleared`, `cart_item_removed` (a simple product becomes variable), `woo_status_changes`,
  `variation_put_on_sale`, `tiers_added`.
- `plan_hash` is the SHA-256 of the canonical plan, the mapping rows and WooCommerce's raw values (including
  `get_price( 'edit' )`).

`POST /accessbay/v1/woo-mappings/adopt` with `{ "product_id": 123, "plan_hash": "<64 hex>", "choice": "keep_woo" }`
(`choice` defaults to `keep_woo`; the other value is `use_accessbay`) applies the plan and answers the same body as
`POST /products/{id}/woo`. `keep_woo` edits the AccessBay prices through the confirmed price-edit path (a revision row
each) with WooCommerce's current price, never a scheduled sale that has not started; a WooCommerce price with more
decimals than the currency allows is refused with `accessbay_woo_adopt_price_precision`, never rounded. The audit row
is `woo_managed.adopted`, with the ids, the choice and the plan hash. A simple product keeps its WooCommerce id and its
product-level mapping row, so an order placed before adopt and paid after still resolves to its price.

Retrying: a repeat after success answers `200` with the existing link. Any change between the preview and the adopt
answers `409 accessbay_woo_adopt_plan_changed`; preview again.

Refusals (`409` unless noted): `accessbay_woo_product_not_found` (`404`), `accessbay_woo_product_managed`,
`accessbay_woo_product_downloadable` (`422`), `accessbay_woo_product_not_mapped` (`404`), `accessbay_woo_adopt_attributes`,
`accessbay_woo_adopt_unmapped_variation`, `accessbay_woo_adopt_mixed_products`, `accessbay_mapping_product_not_active`,
`accessbay_woo_adopt_product_taken`, `accessbay_woo_adopt_mode_conflict`, `accessbay_mapping_price_not_sold`,
`accessbay_mapping_price_unfulfillable`, `accessbay_woo_currency_mismatch`, `accessbay_woo_adopt_price_shared`,
`accessbay_woo_adopt_tier_unsellable`, `accessbay_woo_adopt_price_precision`, `accessbay_woo_adopt_plan_changed`,
`accessbay_woo_sync_busy`, `accessbay_woo_license_server_on` (License Server is on for the product or a variation; the
message names their ids, and the mapping save and remap routes answer it too).

## Retry an order's fulfilment

`POST /accessbay/v1/orders/{id}/fulfilment/retry` re-runs fulfilment for an order whose fulfilment failed. Refusals
(`409`, nothing runs): `accessbay_fulfilment_not_failed` when nothing failed (fulfilled, none needed, or not paid
yet); `accessbay_fulfilment_not_retryable` when a re-run would fail the same way; and
`accessbay_fulfilment_licensed_elsewhere` when the order needs no licence because AccessBay never issues for its
WooCommerce lines: License Server probably licensed them (it is on, or was on after the order was placed), or the order
was placed before its product was connected. That message says which, and names
`wp accessbay licenses issue --customer=<id> --price=<id>` for issuing a licence by hand. A retry of a failed order can
answer it too, after the run, when the run found License Server on for every line still to be licensed.
