---
title: "Pricing table"
description: "Show a product's prices with Buy buttons on any page, with a block or a shortcode, when you sell through WooCommerce."
---
The pricing table shows one product's prices as cards, one per number of sites, with a term switch above them
(for example `1 year | Lifetime`). Each card shows the sites, the price with its term (`$39/yr`, `$199 once`) and a
**Buy** button that opens the WooCommerce checkout with that one variation in the cart.

## Add it to a page

- **Block:** in the editor add **AccessBay pricing table**, then pick the product in the block settings. You can choose
  which term shows first and which tier carries a "Most popular" label (a number of sites, or `unlimited`). The editor
  shows a live preview.
- **Shortcode:** `[accessbay_pricing product="my-plugin"]`. Optional: `default_term="yearly"` or `default_term="lifetime"`, and
  `highlight="5"` (or `highlight="unlimited"`), and `style="outline"` or `style="minimal"` for the other looks.

Colours, spacing and type follow your theme and the block's own settings. The **Buy** button is a normal button of your
theme. To change the look further, see [Match your theme](/guide/match-your-theme/).

## What shows up

A price appears only when it is one-time, active, mapped to a published WooCommerce product or variation that can be
bought, and in stock. Map your variations first in AccessBay > WooCommerce products. Prices that are recurring, archived or
unmapped are left out. With one term there is no switch. If nothing qualifies, visitors see nothing; editors see a
short notice on the page.

## Sale prices

The prices come from WooCommerce, because that is what checkout charges: regular price, sale price, your currency and
your tax display setting. When the variation is on sale the regular price is shown struck through beside the sale price.
Scheduled sales start and end by themselves. AccessBay stores no copy, so a change in WooCommerce shows on the next page load.

## Without JavaScript

The first term's cards are shown, and the other term's cards are still on the page, so nothing is hidden for good.

## Things to know

- **Buy** adds that variation (quantity 1) and lands on the checkout page, whatever your "redirect to the cart page"
  setting says, so reloading checkout does not add it again.
- A buyer holds one tier of a plugin at a time: **Buy** replaces any earlier tier of the same product already in the
  cart, and leaves other products' lines alone. Only the tiers the table shows are replaced, and only when the item just
  added is one of those tiers: a line another extension adds beside it (a bundled or free item) never removes the tier.
- The WooCommerce products screen warns when WooCommerce's price differs from the mapped AccessBay price. A running
  WooCommerce sale alone does not: the screen compares the regular price too.
- Hiding WooCommerce's own shop and product pages is a job for your theme, not AccessBay.
- If a page cache or CDN serves the page, a price change appears after the cache is cleared. Purge it after you change a price.
