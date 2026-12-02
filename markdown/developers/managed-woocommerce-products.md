---
title: "Managed WooCommerce products"
description: "The five REST routes, the catalog/product_changed event and the CatalogWriteGuard extension point behind AccessBay's managed WooCommerce products."
---
## The admin screens that call them

The product editor's **WooCommerce** tab (`#/products/{id}/woocommerce`) reads the status route and calls create, sync, recreate and release; the new-product form calls create after the product is saved when **Sell with WooCommerce** is on; the WooCommerce mapping screen calls the adopt preview and adopt routes and sends the previewed `plan_hash` with the chosen side. A `403 accessbay_forbidden` is shown as a refusal and changes nothing; `accessbay_woo_adopt_plan_changed` (409) makes the screen preview again.

## REST routes

All are `POST`, admin routes, and answer the same body: `managed`, `link` (state `synced`, `failed` or `woo_missing`,
`last_error`, `origin`, `woo_product_id`, `synced_at`, `edit_url`, `view_url`), `tiers` (`price_id`, `name`, `state`,
`woo_variation_id`) and `currency`. `{id}` is a product id or uuid. Order of refusal: 401, 403, 404, then validation.

| Route | Operation | Needs |
|---|---|---|
| `/products/{id}/woo` | `postWooProductStatus` | the plugin's manage capability |
| `/products/{id}/woo/create` | `postWooProductCreate` (optional body `confirm_duplicate`, boolean) | `publish_products` |
| `/products/{id}/woo/sync` | `postWooProductSync` | `edit_product` on the linked product (`publish_products` once that product is deleted, so the sync can mark it `woo_missing`), else `edit_products` |
| `/products/{id}/woo/recreate` | `postWooProductRecreate` | `publish_products` |
| `/products/{id}/woo/release` | `postWooProductRelease` (body `woo_product_id`, integer, at least 1) | `manage_woocommerce` |

Create refuses with 409 instead of making a second shop product. `accessbay_woo_product_hand_mapped`: the product has a hand-made mapping row in the store's current mode to a WooCommerce product of any type and status, trash included. The way out is to disconnect it (`/woo-mappings/unmap`), or to restore it and keep selling it. A row whose product is deleted for good is ignored. No request field gets past it. `accessbay_woo_product_duplicate`: a WooCommerce product that is not in the trash (any status but auto-draft, custom ones included, any type) has the same name or the product's slug as its address, or a product is mapped by hand in the other mode only. Names are compared with entities decoded, curly quotes and dashes made straight, backslashes removed, spaces collapsed and letter case ignored. Send `confirm_duplicate: true` to create anyway; the new variations are mapped in both modes and the other mode's own row stays. `/woo-mappings/list` lists every product mapped in the current mode: those outside its usual filter (published, private or draft; simple or variable) come first, and each row has a `status`. The check runs inside the product's lease, and a retry of an interrupted create (same create token) is never refused because of its own half-made parent. The error `data.matches` lists `{ id, title, edit_url, trashed, connected_mode }` only for products the caller may edit (`edit_product`), and is empty otherwise. `edit_url` is the trash list for a trashed product; `connected_mode` is `test`, `live` or null. At most 20 name or slug matches are returned.

Errors: `accessbay_woo_product_not_managed`, `accessbay_woo_product_not_missing`, `accessbay_woo_sync_busy`,
`accessbay_woo_recovery_ambiguous`, `accessbay_woo_mapping_conflict`, `accessbay_woo_sync_failed` (409), and
`accessbay_woo_product_managed` when a hand mapping targets a managed price or product. The schema is in `docs/openapi.yaml`.

## The `catalog/product_changed` event

Module `catalog`, name `product_changed`, payload `{ product_id: int, actor: int|"cli" }`. Every product create, price
add, edit or archive, and product status change records exactly one, in the write's own transaction. The connector
consumes it and converges the managed product.

## `CatalogWriteGuard`

`AccessBay\Catalog\Application\CatalogWriteGuard::check( ProductId $product, bool $activates ): void` runs before a
catalog write; throw `ApplicationError( RestErrorCode::FORBIDDEN )` to refuse. Add a guard to the shared
`CatalogWriteGuards` registry (`$container->get( CatalogWriteGuards::class )->add( $guard )`); with none added nothing
is checked. The built-in managed-product guard needs `edit_product` on the linked Woo product, or `publish_products` when that product is deleted or not yet created. It also needs `publish_products` when the write activates the product; WP-CLI writes are not guarded by it.
