---
title: "Known limits"
description: "What this release of AccessBay leaves out, and how updating from one release to the next works."
---
This page lists what AccessBay 1.0 leaves out, so you can decide whether it fits your store. The [introduction](/guide/introduction/) says what works today.

## What this release leaves out

- **Native checkout.** Orders come from WooCommerce: a paid WooCommerce order creates the matching AccessBay licence and download. A checkout built into AccessBay, which would let a store sell without WooCommerce, is planned for a later release. Until then you need WooCommerce.
- **Subscriptions.** Invoice and card renewals collected by AccessBay are planned as a Pro feature in a later release. Renewing a licence by paying again for it, through WooCommerce, is planned earlier.
- **Themes and apps outside WordPress.** The SDK updates plugins. Licence updates for themes, and for apps outside WordPress, are planned for a later release.
- **Updates for AccessBay from WordPress.org.** AccessBay is not listed on WordPress.org. The copy you download from the [AccessBay page](https://wpanchorbay.com/plugins/accessbay/) updates itself from the AccessBay update server ([Self-update of AccessBay](/guide/self-update/)). If that is off or blocked, upload the zip in Plugins > Add New > Upload Plugin.

## Setting up products from the command line

You normally manage products and prices on their admin screens ([Products](/guide/products/)). WP-CLI can create them too, which is handy for scripts and for seeding a test site. A create command (`products create`, `prices add`, `customers create-guest`) prints a `Success:` line; `--format=json` prints `{"id":N}` instead and `--format=ids` prints only the new id, for scripts. The `list` and `get` commands print a table, or JSON with `--format=json`. A refused input exits with status 1 and prints the reason code, such as `duplicate_slug`. All of them work in every mode, live included.

| Command | What it does |
| --- | --- |
| `wp accessbay products create --type=plugin --slug=<slug> --main-file=<file> --update-uri-host=<host> [--name=<name>] [--status=draft\|active]` | Creates a product. `--type` is `plugin`, `software` or `digital`; `plugin` needs `--main-file` and `--update-uri-host`. The status defaults to `draft`. |
| `wp accessbay products list` | Lists the newest 200 products; show an older one with `get`. |
| `wp accessbay products get <id>` | Shows one product. |
| `wp accessbay prices add --product=<id> --amount=<minor units> --currency=<ISO code> --seats=<n> --days=<n> [--name=<name>]` | Adds a one-time price whose licence allows `<n>` seats for `<n>` days. |
| `wp accessbay prices list --product=<id>` | Lists a product's prices. |
| `wp accessbay customers create-guest --email=<address>` | Creates a guest customer. Running it again with the same address, in any letter case, returns the same customer. |

`wp accessbay licenses issue --customer=<id> --price=<id>` then issues a licence for what you created. Every command, with `products update`, `products activate` and `products archive`, is on the [WP-CLI](/guide/wp-cli/) page.

## Updating from one release to the next

When you update to a newer release, AccessBay runs only the database changes that release adds and leaves its other tables alone. If a request dies half way through, the next request carries on to the same end state. Both are checked against a real database in the plugin's integration tests.

AccessBay refuses to run an older release over a database that a newer release has already changed. It switches itself off, changes nothing in the data, and shows administrators a notice that gives the database version found, the highest version the older release supports and the steps to go back. Deactivating and deleting the plugin still work.

Two things stay your job:

- Back up your database before you update.
- Keep the zip of the release you are replacing, so that you can go back to it.
