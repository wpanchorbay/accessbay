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
| `/products/{id}/woo/create` | `postWooProductCreate` | `publish_products` |
| `/products/{id}/woo/sync` | `postWooProductSync` | `edit_product` on the linked product (`publish_products` once that product is deleted, so the sync can mark it `woo_missing`), else `edit_products` |
| `/products/{id}/woo/recreate` | `postWooProductRecreate` | `publish_products` |
| `/products/{id}/woo/release` | `postWooProductRelease` (body `woo_product_id`, integer, at least 1) | `manage_woocommerce` |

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
