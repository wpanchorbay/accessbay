---
title: "Manage WooCommerce products from AccessBay"
description: "Let AccessBay create and keep your WooCommerce product, its variations and their prices in step, and what you still edit in WooCommerce."
---
AccessBay can create the WooCommerce product for one of your products and keep it in step. AccessBay owns **what is
sold and at what price**; WooCommerce keeps **how it is shown and taxed**.

## What AccessBay owns

- The product name, the plans (one WooCommerce variation per price) and each plan's amount, and whether the product is on sale.
- These fields are locked in the WooCommerce editor for a managed product. Change them in AccessBay and the change reaches WooCommerce on its own.

## What WooCommerce keeps

- Description, images, categories, tags, tax class, shipping and stock settings, and any field AccessBay does not list above.

## Turn it on

1. Open the product in AccessBay and choose **WooCommerce**.
2. Choose **Sell with WooCommerce**. You need the WooCommerce **publish products** permission.
3. AccessBay creates a draft, checks that WooCommerce stored every amount exactly, and only then publishes it. A plan whose stored amount does not match is kept off sale and shown as failed with an alert.

A product whose Access is **Free download** has no **WooCommerce** tab, because it has no price to sell.

A plan in a currency other than the store's, whose price needs more decimals than the store shows, or whose name is the same as another plan's apart from capital letters, is not synced; the screen says which.

### On the screens

- **Creating a product.** The new-product form has a **Sell with WooCommerce** switch. It starts on when new orders come from WooCommerce (or from both) and WooCommerce is active, and off otherwise. If WooCommerce can't create the product, the AccessBay product is still saved and you land on its **WooCommerce** tab to retry.
- **The WooCommerce tab** shows the sync state (in sync, failed with its reason, or missing in WooCommerce), each plan and whether it is on sale (a subscription plan is listed with the reason it is not), and links to what you still edit in WooCommerce: description, images and categories, the store page, coupons and tax. **Sync now** (it reads **Retry sync** after a failed sync), **Recreate in WooCommerce** and **Stop managing** sit beside the state.
- **No permission.** If you can't edit the linked product in WooCommerce, the tab says AccessBay did not touch it and nothing changed; ask a shop manager or an administrator.
- **WooCommerce mapping.** A managed product's row reads **Managed from AccessBay** with a link to its editor and no connect, change or disconnect control. A hand-connected product has **Manage from AccessBay**, which opens the preview described below; the preview warns when AccessBay's own checkout price changes too.

## Stop managing, or recreate

- **Stop managing** keeps the WooCommerce product and its mappings; they become hand-mapped. It needs the **manage WooCommerce** permission.
- If the WooCommerce product is deleted, the screen shows **Missing in WooCommerce**. **Recreate** makes a new product; orders already placed keep resolving to their plans.
- A managed product or variation cannot be mapped by hand to another price.

See also [Pricing table](/guide/pricing-table/) and [Requirements](/guide/requirements/#woocommerce).

## What you can and can't change in WooCommerce
When AccessBay manages a WooCommerce product, AccessBay decides what is sold and at what price, and WooCommerce takes
the payment. Name, plans and prices are set in AccessBay; WooCommerce keeps everything else.

## What you change where

| In AccessBay | In WooCommerce |
|---|---|
| Product name, plans (one variation per plan), prices and sale prices, whether a plan is on sale, archiving | Description, images, categories and tags, tax, stock, coupons, shipping, payment methods, order emails |

The product's edit screen in WooCommerce shows **Managed by AccessBay** at the top, with an **Edit in AccessBay** link.

## If you change a managed field in WooCommerce

The change is not saved: AccessBay sets the field back to its own value in the same save. This works on the product
screen, in quick and bulk edit, through the WooCommerce REST API and in a CSV import. The other fields you changed in
the same save are kept.

On your next admin page you see one notice, for example: "Name, plans and prices of this product are managed in
AccessBay. Your change to price was not saved. Edit them in AccessBay." Each restore is written to the audit log
(`woo_managed.edit_restored`) with who made the change, how (admin screen, REST or import), the fields, and the price or
status that was tried and the one that was kept.

A few changes are refused outright, because there is nothing to set back:

- **Changing the product type** (for example variable to simple) stops the save with "AccessBay manages this product, so
  its product type can not be changed in WooCommerce."
- If AccessBay can't read its own product at that moment, the save stops with "Try again", so a price is never left
  unchecked.

When a save is stopped, the product keeps the name and status it had before, also when you changed them on the same
screen or in quick edit.

AccessBay never publishes a product from a WooCommerce save. A **variation you add in WooCommerce** under a managed
product is saved as private with no price, so nobody can buy it; add the plan in AccessBay instead.

## Trash, delete and duplicate

- While the product is on sale in AccessBay, AccessBay stops WooCommerce from moving it, or one of its variations, to the trash or
  delete it: "This product is sold through AccessBay, so it can not be moved to the trash or deleted while it is on
  sale. Archive it in AccessBay first." Archive the product in AccessBay first; then you can delete it in WooCommerce.
- **Duplicate** in WooCommerce makes an ordinary product that AccessBay does not manage and that is not mapped to any
  price.

## How AccessBay keeps it in sync

- Every 15 minutes AccessBay syncs again each managed product that did not sync.
- Once a day it compares every managed product with AccessBay, so a change made around WooCommerce (another plugin or
  a direct database edit) is set back, and you get a `woo_managed_drift` alert.
- When you change the store currency or the number of price decimals in WooCommerce, AccessBay syncs every managed
  product right away.

## Health

The Health row **WooCommerce products managed from AccessBay** says:

- **OK** when every managed product matches AccessBay.
- **Warning** when some did not sync (with the error) or were changed outside AccessBay and are not set back yet.
  AccessBay retries every 15 minutes; open the product in AccessBay to see the error and sync again.
- **Critical** when a managed product is gone from WooCommerce. Open the product in AccessBay and choose
  **Recreate in WooCommerce**.

See [Health checks](/guide/health-checks/) for how the screen works.

## Hand over a product you connected by hand

A WooCommerce product you connected to AccessBay prices by hand on the **WooCommerce mapping** screen can be handed over
to AccessBay. From then on you change its name, plans and prices in the AccessBay product editor, and AccessBay keeps
the WooCommerce product in step. WooCommerce still runs checkout, coupons, tax, shipping, payment and its own emails.

Nothing changes on its own: a mapped product stays hand-mapped until you choose **Manage from AccessBay** for it, look at
the preview and confirm.

### Before you start

AccessBay can take over a WooCommerce product when all of these hold. The preview names the first one that does not.

- It is a simple or a variable product (not a variation, and not another product type).
- It is not downloadable, and none of its variations is: AccessBay hands out the files.
- A variable product varies by one attribute only, and every variation that is on sale is connected to its own
  AccessBay price. A simple product is connected at product level.
- Every connected price belongs to one AccessBay product, which is active and does not manage another WooCommerce
  product yet.
- Test and live mode connect it the same way, or only one of them connects it.
- Every connected price is a one-time price in the store currency, and no other WooCommerce product sells it.

### The preview

The preview lists every difference between what WooCommerce shows and what AccessBay holds: the product name, each
plan's name, the regular and sale price, and any scheduled sale dates. You then pick one choice for the whole product:

- **Keep the WooCommerce values** (the default). AccessBay takes the product name, plan names and prices from
  WooCommerce, so **checkout charges exactly what it charged before**. Each price change is saved as a confirmed price
  edit with its own entry in the price's history. Because the AccessBay price is the one that changes, AccessBay's own
  checkout charges the new amount too; the preview says so when it applies.
- **Use the AccessBay values.** WooCommerce takes AccessBay's names and prices. The preview says when this changes what
  WooCommerce charges.

Rules for the prices AccessBay takes:

- It takes the price a cart is charged **now**. A sale scheduled to start later is never taken, and the sale dates are
  cleared, because a managed product has no scheduled sales in 1.0.
- A WooCommerce price with more decimals than the store currency allows (such as `45.005` in US dollars) is not rounded.
  **Keep the WooCommerce values** is then refused; fix the price in WooCommerce, or use the AccessBay values.

The preview also notes:

- A **simple product becomes a variable product** with the same WooCommerce product ID, one variation per plan. A
  shopper who has the old simple product in their cart loses that item. Orders placed before the change still connect
  to their AccessBay price, also when they are paid later.
- Plans the AccessBay product has but WooCommerce does not sell yet are added as new variations.
- A variation that was not on sale goes on sale when its plan is sellable.

### Confirm

Confirm the choice. If anything in WooCommerce or in the connections changed since you opened the preview, AccessBay
refuses with "The product changed since the preview" and shows the new preview; confirm again after reading it.
Confirming twice is safe: the second time answers the product AccessBay already manages. If the WooCommerce product is
by then managed by another AccessBay product, the second confirm is refused instead.

With **Keep the WooCommerce values**, AccessBay first takes WooCommerce's name and prices, then connects the product. If
connecting fails, those name and price changes are set back, so the AccessBay product is as it was before you confirmed;
the audit log records both the change and the set-back.

AccessBay then writes the WooCommerce product. A variation goes on sale only after WooCommerce has stored the right
price. If WooCommerce fails part way, the product shows the error and the next sync finishes the job; until then
WooCommerce charges either the old or the new price, never another one.

### Who can do it

You need the AccessBay admin capability (`manage_accessbay`) and WooCommerce's right to edit that product
(`edit_product`). A shop manager and an administrator have both.

### If you deactivate or delete AccessBay

The WooCommerce products stay in WooCommerce. AccessBay's code is what keeps them in step and locks their fields, so while it is off nothing syncs, the lock is gone, and you can edit or trash the products in WooCommerce like any others. AccessBay is not running to turn an order for them into a licence either.

Deleting AccessBay never removes the WooCommerce products or the data AccessBay saved on them. If you also opted in to delete AccessBay's data (see [Installation](/guide/installation/#deactivating-and-deleting)), its tables go, including the ones that record which products it manages, so a later install does not know them as managed. Without that opt-in the tables stay, and the products are managed again when you reactivate.

### Going back

**Stop managing** in the product editor's WooCommerce panel hands the product back: the WooCommerce product and all its
connections stay, and it is hand-mapped again. A simple product that was converted stays a variable product.

For the REST routes, see [REST conventions](/developers/rest-conventions/#adopt-a-woocommerce-product).
