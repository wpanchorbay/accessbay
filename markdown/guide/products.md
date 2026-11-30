---
title: "Products"
description: "The Products screen, its columns and filters, and what the Draft, Active and Archived statuses mean."
---
Go to AccessBay > Products to see everything you sell: plugins, downloads and bundles. The screen works like the other
lists, so search, filters, saved views and shareable links are described in
[Search and filters](/guide/finding-things/). Select **Add product** to create one.

Until you add the first product the screen says "No products yet". Add the first plugin, download or bundle you sell.

## Columns

| Column | What it shows |
|---|---|
| Product | The product's name. Select it to open the product. |
| Type | Software, Digital download or Bundle. |
| Status | Draft, Active or Archived. |
| Access | Licensed, or Free download if anyone can download it without a licence. Each choice has its own help text. See [Free products](/guide/free-products/). |
| Prices | How many prices the product has. |

Click **Product** to sort by name. You can hide the Type, Status and Prices columns with the columns button.

## Filters and search

- **Status:** Draft, Active, Archived. Tick more than one to see several at once.
- **Type:** Software, Digital download, Bundle.

The search box matches part of a product's name or slug. On the form to add a product, the slug fills in from the name until you type your own.

## Statuses

- **Draft.** Customers can't buy it. A new product starts here.
- **Active.** Customers can buy it. An active product with no active price can't be bought yet, and the product screen
  says to add a price on its **Pricing** tab.
- **Archived.** Customers can no longer buy it. Its prices, orders and licences stay, and it can't be activated again.
  Whether existing customers keep their downloads and updates depends on the **Archived products** setting under
  Settings, General.

The product screen has up to five tabs:

- **Details** and **Pricing** show for every product.
- **Releases** shows for every product except a bundle.
- **Sites** shows for every product except a bundle, to people who can see orders.
- **WooCommerce** shows for every product except a bundle and a product whose Access is Free download.

The title line shows "Products" as a dimmed
link before the product's name, which takes you back to the list.

## Prices and currencies

Prices are part of the free AccessBay plugin; AccessBay Pro adds nothing to how they are entered or shown. Add one on a
product's **Pricing** tab with **Add price**.

- **Currency.** A searchable select of the current ISO 4217 currencies: click the field or press the down arrow, then
  type to search by code (USD), name (euro) or symbol, and pick a match with the arrow keys and Enter (or a click). Only a
  listed currency can be picked. The first price of a product starts with the
  WooCommerce store currency when WooCommerce is active; later prices use the same currency as the first and the field
  is locked, so one product has one currency in the admin. A code
  AccessBay doesn't know is refused with "AccessBay doesn't know this currency", and a code that has left the ISO list (such as HRK) is refused with its own
  message: a new price needs a current currency.
- **Amount.** Type the price as you would write it in that currency, with a point before any decimals and no
  thousands separators or minus sign. Each currency takes its own number of decimals, as ISO 4217 sets them, and the
  hint under the field names them: 0 for JPY (type `1000` for ¥1,000), 2 for USD or EUR (`19.99`), 3 for KWD or BHD
  (`1.234`).
- **Extra decimals are refused, never rounded.** `1000.5` in JPY or `19.999` in USD shows an error under the field,
  which screen readers announce, and nothing is saved until you correct it.

AccessBay stores every amount as a whole number of the currency's smallest unit (cents for USD, yen for JPY, fils for
KWD), so ¥1,000 is stored as 1000 and KWD 1.234 as 1234. Developers: each price in the REST API carries
`minor_digits`, the number of decimals of its currency.

**WooCommerce mapping and currency.** AccessBay Free and Pro both show this on the **WooCommerce mapping** screen. If
a WooCommerce product is mapped to a price in a different currency than the store's, a warning under the row names
both, for example "WooCommerce sells in EUR; this AccessBay price is in USD". Buyers pay in the store currency and
AccessBay does not convert amounts, so give the product a price in the store's currency and map that one. The warning
does not block the mapping.

While a product has no published release, its **Releases** tab shows a warning: buyers can't download it yet. The
warning says what to do next: upload a zip on that tab, then publish it. Until then a customer with a licence sees that
you have not published a version yet. A draft or withdrawn release does not count.

## Where downloads are recorded

Each package that is served writes one row to the download log (AccessBay Free and Pro alike): when, the product and
version, the licence, the customer, the site when the SDK asked, the full IP address, the browser or user agent, and where
it came from (the SDK's update check, the portal, WooCommerce My Account or a direct link). A download that is refused
writes nothing, and the log keeps the product name and version as they were, so a later rename does not change old rows.
Rows are kept for the **Download log retention** setting, 90 days by default.

## How often its licences can move to a new site

A product follows the store's **Site change mode** setting (AccessBay > Settings > Licensing) unless you give it its
own: **self-service** or **request only**, explained in
[How often a licence can move to a new site](/guide/activations/#how-often-a-licence-can-move-to-a-new-site). Set it on
the product's **Sites** tab, in the **Moving to new sites** card, with the **Site change mode** select. The choices are
**Follow the store setting**, **Self-service** and **Request only**. Choose **Follow the store setting** to follow the
store again. The product's choice applies at once to every licence of the product, also the
ones already sold, at their next activation. The allowance and the window are store settings and apply to every
product in self-service.

You can also set it through the REST API, with `POST /accessbay/v1/products/{product_id}/site-change-mode/update` and `mode` set to `inherit`, `self_service` or
`request_only` (staff with the `manage_accessbay` capability). `POST /accessbay/v1/products/{product_id}/site-change-mode`
shows the product's own choice and the mode that applies now. Each change is written to the audit log with the old and
new value. AccessBay Free and Pro work the same way.

## Emailing buyers about a release

When you publish a stable release, AccessBay emails your buyers for you, a few at a time so a large list never floods the mail provider. The product's releases list shows what became of it under each release's status:

- **Emailed N buyers** (for example "Emailed 3 buyers"): the mail provider accepted that many emails.
- **Queued for N buyers, M emailed so far**: the emails are still going out. The line becomes "Emailed N buyers" when they are all sent.
- Nothing is shown for a release that was not announced: a beta, a draft, a withdrawn release, or one published while release emails were off.

Who is emailed: the **first stable release** of a product goes once to every buyer who bought before it, so they know the download exists. Each **later stable release** goes only to buyers who turned on **Email me when a new version is out** in their account (see [New version emails in the buyer's account](/guide/orders/#new-version-emails-in-the-buyers-account)). Beta releases are never emailed. A buyer is emailed at most once per release, however often you publish or promote it again. Each new-version email has a stop link; the first-release email does not.

AccessBay Free and Pro work the same way. To stop all release emails, turn off **Email buyers about new releases** in AccessBay > Email settings.

## Selling it on a page

To show a product's prices with Buy buttons on a page of your site, use the pricing table block or shortcode. See
[Pricing table](/guide/pricing-table/).

## The plugin details popup

Customers who run a plugin you host see "View version x.y details" beside an update on the Plugins screen and on
Dashboard > Updates. That popup shows your plugin's `readme.txt`, the way a plugin on wordpress.org does.

Ship a `readme.txt` in the format wordpress.org uses in the plugin's zip, at the top level of the plugin folder. When you
upload a release, AccessBay reads it:

- Each `== Section ==` becomes a tab of the popup. `== Description ==`, `== Installation ==`,
  `== Frequently Asked Questions ==` and `== Changelog ==` are the usual ones; any other section you write is kept.
- The header lines give the popup its **Requires at least**, **Tested up to** and **Requires PHP** values.
- Inside a section, `= Heading =` lines, `*` and `-` lists, numbered lists, paragraphs, `**bold**`, `*emphasis*`,
  `` `code` `` and `[text](https://example.com)` links work. Other HTML is shown as plain text, and a link must start with
  `https://`, `http://` or `mailto:`.
- A section you leave out has no tab. The popup has no download button: updates still install from the Plugins screen.

The popup reads the same public release information as the update check, so it works for customers whose licence has
lapsed. If AccessBay can't be reached, WordPress shows its own default popup instead.
