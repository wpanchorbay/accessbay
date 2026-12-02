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

## Check an upload with its SHA-256

Every row of the **Releases** tab, draft or published, shows the SHA-256 of the uploaded zip, shortened to its first and last 8 characters. **Copy SHA-256** copies the whole hash (a screen reader says it was copied), so you can compare it with the hash of the file on your own computer, for example with `sha256sum plugin.zip`. A release with no recorded hash shows a dash.

## Replace the file of a release

Sometimes the zip of a release is wrong: a broken header, a missing file, a wrong requirement. **Replace file of 1.4.0** on a release's row swaps in a corrected zip of the **same version**. It is on every release that is not withdrawn, and needs the `publish_accessbay_releases` capability.

### How to replace

1. Select **Replace file of 1.4.0** and choose the corrected zip. It must carry the same version as the release. A zip with another version is refused.
2. Select **Check file**. AccessBay inspects the zip and shows the stored file and the new file with their SHA-256 hashes, any requirement that would change (such as **Requires PHP**), and a verdict. Nothing changes yet.
3. If the file can be replaced, type the version to confirm and select **Replace 1.4.0**.

A draft is replaced freely. A published release keeps its version, its channel and its publish date. Its changelog, readme and requirements come from the new zip. If the new zip is the same file that is already stored, AccessBay says so and changes nothing.

### Safe or forced

AccessBay looks in its records for any sign that the version was used: counted downloads, the download log, used download links, licence timelines, sites activated on this version, a higher one or an unknown one, install reports, release emails that were queued or may still be, and whether the records go back far enough. If it finds none, the file can be replaced.

Two more things count as use, because AccessBay cannot rule it out: a write to the download log that failed (`log_write_failed`), and file storage that is not confirmed to be private (`storage_exposure_unknown`).

Right after a publish, AccessBay may not have worked out yet which buyers to email, and that also counts as use. Wait a few minutes and check the file again. If the answer stays the same, make sure scheduled tasks run on your site.

A record that cannot be read counts as use. So does a version published before AccessBay counted downloads.

If it finds use, the verdict is **This version has been used**. If it finds no use but cannot rule it out, the verdict is **AccessBay cannot show this version was unused**. In both cases the default choice is **Publish a higher version**. **Replace anyway** is open only to a site administrator, who must also give a reason of 10 to 500 characters (kept in the audit log), type the version and enter their current WordPress password.

Some files are refused even then: a withdrawn version, a zip with another version number, a stored file that does not match its record, a signing key that has changed (run `wp accessbay releases resign` first), or file storage that is not ready. A file is also refused when the signing key is not available (`signing_unavailable`), when the signature of the stored file cannot be checked (`signature_unverified`), or when the signed details do not match the stored file (`payload_mismatch`).

In the screen, forcing is a separate step: the button **Replace anyway…** opens a dialog titled **Replace 1.4.0 anyway?**, and its button reads **Replace 1.4.0 anyway**. A refused file has no such button.

### What "No use was recorded" means

It means AccessBay's records show no sign of use of that version, in test mode or live, since the date shown. It does not mean no copy exists. A zip may have been sent by hand, or copied before records were kept, and logs are pruned (see [Plugin settings](/guide/plugin-settings/#how-log-retention-affects-replacing-a-file)). AccessBay can say "no sign of use". It cannot say "no one has it".

### Publish a higher version instead

When the check finds use, publish the corrected zip as the next version, for example 1.4.1. Sites that have 1.4.0 are offered 1.4.1 and update. When in doubt, this is the safer choice even if the check found nothing.

### What buyers and sites see after a replace

- New downloads give the new file. Download links that were open are cancelled. The buyer starts the download again, from the account page or the update screen of their site, and gets a new link for the new file. A download already running finishes with the old file.
- A site that has not installed the version yet gets the new file. The update files may show the old details for up to a day because of caches.
- **A site that already installed this version gets no update offer.** Sites are offered only a higher version, and the version number did not change. Such a site keeps the old file until you publish a higher version or the customer reinstalls by hand.
- The version now has two different files under one number and one publish date. The old file stays stored, out of buyers' reach, and its signature stays valid for anyone who holds both.
- After each replace of a published release, AccessBay emails the site's administrator address and writes `release.replaced` to the audit log, with both hashes, the reason and who did it. That entry is never pruned.

### If the connection is lost

Stay on the page until the replace has finished. The dialog does not close while it works, and your browser asks before you reload. If the connection drops, or the server's answer cannot be read, AccessBay does not guess: it says that it is not known whether the file was replaced. Select **Check the file again**. If the new file is already stored, the check says so and nothing is replaced twice.

### When the public files are pending

After a replace, AccessBay writes the public update files for the version. If that stops half way, the screen says the file is replaced but the public files are still being updated, and shows **Finish update** (or **Retry**). Select it with the same zip. Until it is done, update checks see a hash that does not match, and sites keep what they have. See [Troubleshooting](/guide/troubleshooting/#replace-file-says-the-public-files-are-not-up-to-date).

### Withdrawn releases and the old file

A withdrawn release cannot be replaced. Publish a new version. After a replace the old file stays stored. From the command line you can put it back (see [Replace a release's file](/guide/wp-cli/#replace-a-releases-file)).

### Through the REST API

`POST /accessbay/v1/releases/{id}/replacement/check` takes the zip (multipart field `package`) and writes nothing. `POST /accessbay/v1/releases/{id}/replacement` replaces the file. Both need the `publish_accessbay_releases` capability. The replace call takes `expected_old_sha256`, `expected_new_sha256` and `confirm` (the version), and for a forced replace also `force`, `reason` and `password`. A forced replace is allowed 5 tries in 15 minutes. These tries are counted together with the tries of the Erase all data button, so the two routes never give more guesses at the password than one.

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
