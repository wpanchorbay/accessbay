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

- **Creating a product.** The new-product form has a **Sell with WooCommerce** switch. It always starts off; you turn it on. Leave it off if your shop already sells the product: connect the existing WooCommerce product by hand on the **Mapping** screen instead, so the shop does not end up with two products. If WooCommerce can't create the product, or already has one, the AccessBay product is still saved and you land on its **WooCommerce** tab.
- **Already in the shop.** **Sell with WooCommerce** (on the tab or in the form) does not create a second product silently. If a WooCommerce product of any status except trash has the same name (capital letters, extra spaces, backslashes, and curly or straight quotes and dashes make no difference) or the same address (slug), the tab shows it with a link and says to connect it by hand. If you really want a new one, **Create a new one anyway** asks you to confirm. If the product is already connected to a WooCommerce product by hand, nothing creates another: that product can keep selling as it is, and **Manage from AccessBay** on the Mapping screen is optional and may not be available for every product. This holds when the connected product is in the WooCommerce trash too. To have AccessBay create a new one, disconnect the existing product on the Mapping screen. That screen lists every connected product: one in the trash or pending review comes first, shows its status, and can only be disconnected. Or restore it and keep selling it. A product connected only in the other mode (test or live) is shown as a match you may confirm past. The new product is then connected in both modes, and the old connection stays until you switch to that mode and disconnect it. A connection to a product that was deleted for good does not block anything. You only see the product's name and link if you may edit it in WooCommerce.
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

## Test and live orders

An order follows the mode of its payment, not only AccessBay's setting. A test payment gives a test order and test keys.
A real payment gives a live order and live keys. Bank transfer and payment methods AccessBay does not know follow
AccessBay's mode, and so does an order with nothing to pay. For such an order, AccessBay adds a notice on the Health
screen, once for each payment method. AccessBay keeps the first answer, so changing a
gateway or the setting later does not change an order that is already placed.

When a payment method does say whether a payment is real or a test, AccessBay never guesses. If it cannot
tell which it was, it issues no key and raises a critical alert. (A real payment through a method AccessBay does not know
follows AccessBay's mode, so such a payment made in test mode becomes a test order.) Look the payment up in your payment
provider, add the order custom field
`accessbay_payment_mode` with the value `live` or `test`, then set the order to Processing and back to Completed.
AccessBay then uses your value and raises another alert, so you can check it.

Two more cases make AccessBay wait or warn instead of giving a wrong key:

- **A real payment while AccessBay is in test mode.** The buyer gets a live key, and it works once you switch to live.
- **A real payment and no secret key.** The key waits. Run `wp accessbay keys init`, or `wp accessbay keys restore` if
  this site had a key before. AccessBay then issues the key by itself. See [Health checks](/guide/health-checks/).

While a key waits, the buyer's order page, thank-you page and WooCommerce order email say "Your licence key is being
prepared. We will email it to you as soon as it is ready. You do not need to pay again." If AccessBay stopped trying, they
say "We could not finish preparing your order. Please contact support and quote your order number."

A test order and its licences show in the customer portal only while AccessBay is in test mode, or in their own order
link. The email for an order follows that order's mode: a test order's email stays held after you go live, and a live
order's email is sent while AccessBay is still in test mode. In that case the key does not work yet, and the email and
the portal say "Your licence key will start working shortly. You do not need to do anything."

### Switching mode

Before it switches, AccessBay checks your product connections. If some WooCommerce products are connected in only one
mode, it lists each product and says what an order paid in the other mode would get: the product's price and licence
terms, or no licence key. You then choose to **copy** the missing connections into the other mode, or **skip** them. A
copy never replaces a connection that exists, and it leaves out products deleted from the shop. It runs the same checks
as connecting a product by hand. If one connection fails them, nothing is copied, the mode is not switched, and AccessBay
lists each product with the reason. If a copy fails or meets another change, send the same request again.

## Orders paid offline

A bank transfer or cheque order waits on hold until you confirm the money. A key goes out only when WooCommerce has
recorded a payment on the order. By default that happens when you set the order to **Completed**.

To send keys sooner, open **Settings > General** and change **Send licence keys for orders paid offline**:

- **When the order is Completed** (the default). Only Completed sends the key.
- **When a staff member marks it Processing or Completed.** When a staff member who can edit shop orders moves an order
  to Processing, AccessBay treats the payment as confirmed and the key goes out. It does not count when the staff member
  is the order's own buyer, when a background job or a checkout moves the order, or when the order is already in
  Processing. Set those to Completed. A status change that an app or a payment plugin makes under a staff login also
  counts.

An order that also has a product WooCommerce says needs processing, such as a physical one, is different: WooCommerce
records its payment when you move it from on hold to Processing, so its key goes out then under either choice. Leave such
an order on hold until you have the money.

Cash on delivery always waits for Completed, whichever you choose. Choose the Processing option only if you check the
money before you move an order to Processing. A card payment that is authorised but not captured has no payment recorded
either, so do not move it to Processing before you capture it.

An order of AccessBay products that reaches Processing with no payment recorded gets a note on the order: "No licence
key sent: no payment recorded. Mark the order Completed when it is paid." The buyer's thank-you page says "Your licence
key will be emailed as soon as your payment is confirmed." AccessBay also raises an alert, once for each payment method
and never for cash on delivery. See
[An order in Processing sent no licence key](/guide/troubleshooting/#an-order-in-processing-sent-no-licence-key).

## Orders with other products

An order with an AccessBay product completes by itself when every other line is a product WooCommerce says needs no
processing, such as a downloadable virtual product. A line that needs shipping keeps the order in Processing, and so does
a line whose product License Server issues keys for. A mixed order that a staff member moves to Processing by hand stays
in Processing.

## Orders you change after payment

AccessBay makes keys for the lines it recorded when the order was paid. If you add a product to the order, or raise a
quantity, after that, AccessBay makes no key for the addition and will not. It raises an alert once for each added
licence product and each raised quantity (an added line that is not a licence product is only logged). Issue the extra
keys by hand. Refunds and disputes on the order still work. See
[A product added to a paid order has no licence key](/guide/troubleshooting/#a-product-added-to-a-paid-order-has-no-licence-key).

## If you used License Server before

The License Server plugin issues its own key when a WooCommerce order is completed, for each product or variation
where License Server is turned on. If AccessBay sold the same product too, one purchase would give the buyer two keys.
AccessBay prevents that in three ways, and it never changes License Server's settings or data, so License Server keeps
working for its own older orders (a refund there still revokes its key).

- **Connecting is refused while License Server is on.** Connecting a product on the **WooCommerce mapping** screen, and
  **Manage from AccessBay**, are refused while License Server is on for the product or any of its variations. The
  message names the product and variation ids. Turn License Server off for each of them in WooCommerce first, then
  connect the product.
- **An order line License Server licenses gets no AccessBay key.** If License Server is on for a connected product
  when AccessBay first sees an order for it, or the order was placed before License Server was turned off for it,
  AccessBay issues no key for that line, and never will, even after you turn License Server off or retry the order.
  AccessBay notes License Server's setting each time it reads it (at payment, when it places an order, when you connect
  a product, and once when you update to this version), and the moment you turn it on or off for a product or
  variation. So an order paid while License Server was on stays License Server's even if the order reaches AccessBay
  late, and the first order placed after you turned it off gets its AccessBay key. The other lines of the order are
  issued as usual.
- **An order AccessBay had not issued a key for yet.** An order placed before AccessBay started making this check, whose key was
  never issued (its first try failed), is checked again before its first key. AccessBay issues no key for a line if
  License Server is on for its product now, or the order was placed before License Server was turned off for it.

**Switching a product over from License Server.** Turn License Server off for the product and its variations in
WooCommerce, then connect the product in AccessBay. Orders placed up to that second stay License Server's; orders
placed after it get AccessBay keys. AccessBay records the switch when you make it. If it could not see the switch (it
was inactive then, or the setting was changed straight in the database), it counts the switch as the last moment it saw
License Server on, usually the last paid order of that product. In that case, right after you turn License Server off,
open **Manage from AccessBay** for the product on the **WooCommerce mapping** screen and close the dialog without
confirming: opening it reads License Server's setting and records the switch at once (connecting the product, or moving
it to another price, does the same). Doing it later never changes an order already refused. Don't disconnect the
product and connect it again for this: a new connection counts from that moment, so older orders that have not reached
AccessBay yet get no AccessBay key. An order created while License Server was on and paid or completed after the switch
(a bank transfer, for one) gets no AccessBay key either, because its date is when it was created: issue it by hand. If you turn License Server off, on and off again, AccessBay keeps only the latest switch: an
order placed in the first off period that reaches AccessBay only after the second switch gets no AccessBay key, so issue
it by hand. If AccessBay could not record License Server's setting at a payment, the **Health** screen shows a
`woo_license_server_sighting_failed` alert for that order: check after it reaches AccessBay that the buyer holds only
one key. If it could not record a change of the setting on a product, it shows a `woo_license_server_change_failed`
alert naming the product: if you just turned License Server off for it, open **Manage from AccessBay** for it and close
the dialog before its next order, or check that order's key by hand. If License Server was turned on for a product
while AccessBay could not see it, and you then turn it off in WooCommerce, the orders placed before that moment get no
AccessBay key, even one placed while License Server was still off: issue such an order by hand.
- **An old order gets no AccessBay key.** An order placed before its product was connected to AccessBay was probably
  licensed outside AccessBay. If AccessBay first sees it later (a partial refund, a status change, a dispute or the
  daily check touches it), AccessBay issues no key for those lines, and never will. The order's date is the earlier of
  when it was created and when it was paid, because WooCommerce dates an old order "paid" at the moment its status
  changes. So an order created before you connected the product and paid after it (a bank transfer, for one) gets no
  AccessBay key either: issue it by hand.

Each time, the **Health** screen shows an alert with the order and the product. **Retry** on such an order in AccessBay
is refused with the reason, so a retry never issues a second key. The buyer sees no error: when the order holds no
AccessBay key, the thank-you page says where to find licence keys, as for any order AccessBay has nothing to issue for. Check that the buyer has
a key for the order from License Server, or from the system you sold with before. If they don't, issue one by hand in
License Server, or in AccessBay with `wp accessbay licenses issue --customer=<id> --price=<id>` (see
[WP-CLI](/guide/wp-cli/)). Retry never issues it: the refusal is permanent.

**Your customers' account menu.** While License Server's keys are not all imported into AccessBay, the buyer's My
Account page shows two tabs: **Licences and downloads** (AccessBay) and **Older licences** (License Server's own). Once
every key is verified as imported, the Older licences tab is hidden. Until then no buyer loses sight of a key.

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
- License Server is off for it and for each of its variations (see
  [If you used License Server before](#if-you-used-license-server-before)).
- A variable product varies by one option only, and every variation that is on sale is connected to its own
  AccessBay price. A simple product is connected at product level.
  A product that varies by two or more options (for example size and colour) is refused on purpose: a managed product
  uses one option, called "Plan". Keep it connected by hand, which works as before, or rebuild it in WooCommerce with one
  option and try again.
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
