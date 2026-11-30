---
title: "Free products"
description: "Give away a product with no licence key. How to make a product public, how people download it, and what AccessBay records."
---
A free product is a product anyone can download without a licence key. Use it for a plugin you give away, or for the
free edition of one you also sell. AccessBay still signs the release information and checks every package, so a free
plugin updates as safely as a paid one.

## What "public" means

Each product has an access setting with two values:

- **licensed** (the default; **Licensed** in wp-admin). A download needs a licence with access: the customer portal checks the buyer's licence,
  and the SDK checks the activation.
- **public** (**Free download** in wp-admin). Anyone can ask for the newest release of the product without a key.

A price of 0 doesn't make a product free. A product with a 0 price still needs an order, a licence and a site seat. Public
is the setting that removes the key.

A public product still has to be **active**, and it needs a published release with a package. A draft or archived
product, or one with no release, answers the same way as a product that doesn't exist.

## Make a product public

There are two ways. Both do the same thing.

### In wp-admin

1. Go to AccessBay > Products. Select **Add product** for a new product, or open an existing one.
2. Under **Access**, choose **Free download**. The other choice is **Licensed**, the default.
3. Select **Create product** (new) or **Save changes** (existing).

When you switch an existing product to Free download, AccessBay asks "Make *product name* a free download?" It says
that anyone will be able to download the latest release and get updates without a licence, as soon as the product is
active. Select **Make it free** to confirm. You can switch it back to **Licensed** at any time.

The product list has an **Access** column. It shows **Licensed** or **Free download** for each product.

Only people with the `publish_accessbay_releases` capability can change the access. Administrators have it by default.
A shop manager can open the product but sees the Access choice greyed out, with a note that only people who can publish
releases can change it. A free product gives its releases away, so it needs the same permission as publishing a
release.

### With WP-CLI

You can set the access when you create a product:

```sh
wp accessbay products create --type=plugin --slug=my-free-plugin --main-file=my-free-plugin/my-free-plugin.php --update-uri-host=example.com --access=public
```

You can also change an existing product, by its id:

```sh
wp accessbay products update 12 --access=public
```

Run it again with `--access=licensed` to stop giving the product away.

### After you change it

The change takes effect on the next request. A download address issued in the last minute is refused when it is used.
AccessBay writes each change to its audit log as `product.access_changed`.

## How people download it

Public downloads use one route, `POST /accessbay/v1/packages/public`, with no sign-in and no key. The body holds the
product's slug, and `channel` if you offer a beta:

```sh
curl -X POST "https://your-store.example/?rest_route=/accessbay/v1/packages/public" \
  -H "Content-Type: application/json" \
  -d '{"product":"my-free-plugin"}'
```

The answer is the same as for a licensed package: a one-use `url`, when it expires (60 seconds from now), the `version`,
the `sha256` and `size` of the file, and the signed `manifest`. Fetch the `url` before it expires. The route is in the
[API reference](/api/).

Sent as a form post instead of JSON, the route answers with a redirect (303) to the download address. That is what a
Download button on a web page needs: a form that posts the product's slug and sends the visitor to the file.

An SDK plugin does this for you. A plugin whose vendor set `'access' => 'public'` updates through the same route, with
no licence screen to fill in. See the [SDK](/developers/sdk/#free-products).

AccessBay picks the release the same way it does for a licensed product. A release you have withdrawn, or one that a
security advisory blocks, isn't offered.

### Limits

The route takes ten requests a minute from one address. An IPv6 network gets eight times that, and the whole route takes
3,000 a minute. Someone who asks for products that don't exist is stopped sooner, at 30 failed lookups a minute from
one address. An answer over a limit is a 429. These limits protect your server and don't cap your downloads in total:
the file itself is served by your site or your file storage. If you expect a lot of traffic, put the file on a CDN or on
object storage rather than on your web server.

## What AccessBay records

A public download records no buyer data. There is no order, no customer, no licence and no site.

AccessBay does add one to a counter. The counter has one row for each release, each day (in UTC) and each source:

| Source | What it is |
|---|---|
| `sdk` | A public download asked for as JSON, which is how a plugin using the SDK's free-product mode asks |
| `web` | A public download asked for by a form post, which is how a Download button asks |
| `licensed` | A licensed download by a site with an activation |
| `portal` | A customer downloading from the customer portal |

The count holds nothing about who downloaded. It is also approximate. A download counts when the one-use download address is used, not when AccessBay hands it over and not when the file
finishes arriving. There is no check for the same person downloading twice, and a
count that fails to save leaves that day one short. Read it as a trend, not as the number of people.

The counts are stored in the `accessbay_download_counts` table.

AccessBay's request log, which every route writes to, keeps the full IP address of the visitor. Rows written before
AccessBay 1.0.0 keep a shortened one. See
[Install statistics](/guide/install-statistics/#what-the-request-log-keeps).

## Statistics for a free plugin

A free plugin can also send an anonymous daily count of the sites that run it, so you can see how many installs you
have. That is a separate feature with its own consent rules. See [Install statistics](/guide/install-statistics/).
