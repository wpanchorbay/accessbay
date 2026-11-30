---
title: "Features and use cases"
description: "Everything AccessBay does today, grouped by what you do with it, and the kinds of software business it fits."
---
AccessBay turns the WooCommerce store you already have into a licence server for the plugins and software you
sell. This page lists what works in the current release. Anything planned is on the [Roadmap](/roadmap/), not here.

## Features

### Products and releases

- **Products and prices.** Create what you sell as software (a plugin), a digital download or a bundle. Each product
  has prices, and a product stays a draft until you make it active. See [Products](/guide/products/).
- **Releases.** Upload a release, publish it, and withdraw it if it is bad. The software you sell receives
  a published release as an update.
- **Archiving.** Archiving a product ends new sales. You choose whether customers with a valid licence keep their
  downloads and updates ([Plugin settings](/guide/plugin-settings/)).

### Licensing

- **Licence keys, sites and site limits.** A paid order creates a key. The buyer's site activates it, and each licence
  allows a number of sites. See [Licences](/guide/licences/) and [Sites](/guide/activations/).
- **Control from the admin.** Extend a licence by a number of days, change its site limit, suspend it, revoke it or replace its
  key. Deactivate a site and it stops counting toward the site limit.
- **Staging sites.** AccessBay can treat a copy of a site as staging, with its own allowance.
- **Test mode.** Keep test orders and licences apart from real ones, and try the licence calls in the API test
  tool.

### Orders and checkout through WooCommerce

- **Paid orders create licences.** You connect each WooCommerce product to an AccessBay price, and a paid order issues
  the licence on its own. You can change or disconnect a connection later; orders already placed keep their price.
- **Refunds and disputes reverse access.** A refund on the order ends the licence's access. You record a dispute on
  the order in AccessBay.
- **Orders screen.** See where each order came from, its payment status and whether AccessBay issued the licences they
  paid for. See [Orders](/guide/orders/).

### Delivery and updates

- **Updates in wp-admin.** Your customers' sites are offered new versions of your plugin in the usual
  WordPress way, from your own site.
- **Signed and short-lived.** Update information is signed, and download links expire.
- **Client SDK (beta).** Add the SDK to your plugin to activate a licence and ask your site for updates. It
  comes as a separate zip with each release, and gives you a licence screen, WP-CLI commands and a Site Health test.
  It can also deliver a free plugin with no licence at all. See [SDK](/developers/sdk/).

### Customers

- **Key on the thank-you page and in email.** The buyer sees the licence key right after paying and gets it by email.
- **Customer portal.** Buyers see their licences and sites, and download the latest or an earlier version of the
  software, without writing to you.
- **Customer list.** See who bought, with email, company and country.

### Email

- **Failover.** Licence emails go through a list of providers you order. If one fails, the next sends the email.
- **Providers.** WordPress mail (`wp_mail`) by default, plus SMTP, Twilio SendGrid, Mailgun, Postmark, Resend, Brevo,
  SMTP2GO and ZeptoMail. See [Email setup](/guide/email/).
- **Log and alerts.** A log of every email, regular checks of each provider, and an alert when one fails and when it
  recovers.

### Admin

- **One place to run it.** Products, orders, licences, sites, customers and your WooCommerce products all live
  under AccessBay in wp-admin, with a home screen that lists the next steps.
- **Search and saved views.** Search licences, customers, orders, products and settings from anywhere, and filter and
  save views on every list. See [Search and filters](/guide/finding-things/).
- **Light and dark.** Choose the look in the theme menu.
- **Menu your way.** The WordPress menu collapses on the AccessBay screen; each person can turn that off.

### REST API and WP-CLI

- **REST API.** Every route is under `accessbay/v1` and listed in the [API reference](/api/). In 1.0.x the admin
  routes take a signed-in administrator and the licence routes take a licence key; read
  [REST conventions](/developers/rest-conventions/). API keys for your own tools are planned for a later release.
- **WP-CLI.** `wp accessbay` commands cover products, prices, releases, customers, licences, health and keys, for
  scripts and for setting up a test site.

### Health and security

- **Health checks.** AccessBay checks its own setup (secret, database, background tasks, email, clock, file storage)
  and tells you in plain words how to fix a problem. See [Health checks](/guide/health-checks/).
- **A secret you control.** Stored keys and credentials are encrypted with a secret kept in your server
  configuration. See [The secret key](/guide/secret-key/).
- **Usage statistics you can see and switch off.** AccessBay sends one anonymous count a day to the AccessBay update
  server on wpanchorbay.com: its own version, the WordPress and PHP versions, and a random install id. It sends the site
  address and admin email only if an administrator ticks a box, and one line in `wp-config.php` turns the count off.
  [Network calls](/developers/network-calls/) lists every request AccessBay and the SDK make, and what each one
  sends.
- **Your data stays.** Deleting the plugin keeps your records unless you opt in to remove them, and you can erase
  everything on purpose from the Settings screen.

### Free products and install statistics

- **Free products.** Set a product's Access to Free download, in wp-admin or with WP-CLI, and anyone can download its newest release, and get updates for it,
  without a licence key. The download records no buyer data. AccessBay counts downloads per release and day. See
  [Free products](/guide/free-products/).
- **Install statistics.** Plugins you build with the SDK can send an anonymous daily count, so you can see how many
  sites run which version of your plugin. Sites share their address and admin email only if they choose to, and
  AccessBay's WordPress privacy tools can export and erase those details. See
  [Install statistics](/guide/install-statistics/).
- **AccessBay updates itself.** The copy you download from wpanchorbay.com is offered new versions in wp-admin, like
  any other plugin. See [Self-update of AccessBay](/guide/self-update/).

### Free and Pro

Everything above is in the free plugin, which works fully on its own. AccessBay Pro is in development and not released
yet, so nothing on this page is Pro only today. Its features, [beta releases](/guide/pro-beta-releases/) and the
[Versions report](/guide/pro-versions-report/), are described ahead of release. The other planned Pro features are on the [Roadmap](/roadmap/).

## Use cases

- **Sell a plugin with a yearly licence.** Create a software product with a price that allows a number of sites for a
  number of days. Buyers get a key, activate it in the plugin, and keep receiving updates while the licence is active.
- **Sell a licence for your own software.** Issue a key for each customer. Your software activates and validates it
  against your site through the licence routes in the [API reference](/api/), and the answers are signed.
- **Updates only for paying buyers.** Releases are offered only to sites with a valid licence, and a refund or dispute
  ends access.
- **Limit and manage sites.** Give each licence a site limit, allow a few staging sites, and deactivate a site
  from the Sites screen when a customer moves.
- **Support a customer.** Look up an order, licence or customer from one search box, extend a licence, change its site limit or
  replace a lost key.
- **Keep selling when email breaks.** Add a second provider, and a customer who just paid still sees their key on
  screen and by email.

## What comes next

Renewals, updates for themes and software outside WordPress, a checkout without WooCommerce, subscriptions and more are planned. See the [Roadmap](/roadmap/) for the
order, and [Known limits](/guide/known-limits/) for what this release leaves out.
