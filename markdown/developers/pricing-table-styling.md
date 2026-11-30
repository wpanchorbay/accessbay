---
title: "Pricing table styling"
description: "The CSS custom properties, class names, filter, block styles and setting you can rely on when you style the pricing table."
---
This page is the frozen styling surface of the [pricing table](/guide/pricing-table/). Everything listed here stays
the same until a major version, and a change is in the [changelog](/changelog/). Everything not listed can change in any
release. For a walk-through with examples, see [Match your theme](/guide/match-your-theme/).

## Custom properties

AccessBay's CSS only reads these, with a default. It never declares them, so a value you set anywhere above the table
(or on `.accessbay-pricing`) always wins.

| Property | Default |
| --- | --- |
| `--accessbay-accent` | none: the text colour |
| `--accessbay-accent-text` | `contrast-color()` of the accent where the browser has it |
| `--accessbay-pricing-gap` | `1rem` |
| `--accessbay-pricing-card-min-width` | `13rem` |
| `--accessbay-pricing-card-padding` | `1.5rem` |
| `--accessbay-pricing-card-background` | a faint tint of the text colour |
| `--accessbay-pricing-card-border-color` | a tint of the text colour |
| `--accessbay-pricing-card-border-width` | `1px` |
| `--accessbay-pricing-card-radius` | `.75rem` |
| `--accessbay-pricing-card-shadow` | `none` |

`--accessbay-accent` and `--accessbay-accent-text` are brand properties: the customer portal and the thank-you page read
them too. The block's own **Block spacing** setting writes `--accessbay-pricing-gap` for you.

## Classes

All classes start with `accessbay-pricing`. Each rule AccessBay ships has the specificity of one class (0-1-0), with no
`!important`. A rule of yours that is stronger (two classes, or a class and a tag) beats it in any order; a one-class
rule beats it when it comes later in the page. The stylesheet is enqueued on `wp_enqueue_scripts` when the current
singular post has the `accessbay/pricing` block or the `[accessbay_pricing]` shortcode, so it prints in the head, before
the Customizer's Additional CSS (`wp_head` priority 101) and a one-class rule there wins. A table rendered anywhere else
(widget, template, a page builder) enqueues it while rendering, which prints in the footer, after Additional CSS: prefix
your selector with `.wp-block-accessbay-pricing` or `body`. A variation's own look (Outline, Minimal) is written as
`var(--accessbay-pricing-card-<x>, <default>)`, so the public custom properties still win on a variation.

| Class | Element |
| --- | --- |
| `accessbay-pricing` | The wrapper (the block adds `wp-block-accessbay-pricing`, a variation adds `is-style-outline` or `is-style-minimal`). |
| `accessbay-pricing__switch` | The term switch. |
| `accessbay-pricing__option` | One term choice in the switch. |
| `accessbay-pricing__option-input` | The radio input. |
| `accessbay-pricing__option-label` | The visible text of a choice. |
| `accessbay-pricing__group` | The cards of one term. |
| `accessbay-pricing__term` | The term's heading. |
| `accessbay-pricing__cards` | The grid of cards. |
| `accessbay-pricing__card` | One card. `is-highlighted` is added to the "Most popular" card. |
| `accessbay-pricing__badge` | The "Most popular" label. |
| `accessbay-pricing__seats` | The number of sites. |
| `accessbay-pricing__price` | The price line. |
| `accessbay-pricing__regular` | The struck-through regular price, on sale. |
| `accessbay-pricing__amount` | The price to pay. |
| `accessbay-pricing__suffix` | The term suffix (`/yr`, `once`). |
| `accessbay-pricing__buy` | The **Buy** link. It also carries `button` and your theme's button class (`wp-element-button` on a block theme), so the theme styles it. |

Select by these classes only. A rule on a tag name (`.accessbay-pricing h3`) breaks when the markup changes.

## Not public

These can change in any release, so do not select, read or depend on them: `--ab-*` and `--wpa-*` properties, `wpa:`
classes, element ids, style and script handles, `data-*` attributes, the `is-enhanced` class, `accessbay-pricing__sr`,
`accessbay-pricing__groups`, `accessbay-pricing__notice`, tag names, and the default values above.

## The skin filter

```php
add_filter( 'accessbay/pricing/skin', '__return_false' );
```

`accessbay/pricing/skin` (bool, default true) decides whether the decoration ships. With `false` only the structure
ships: the card grid, the term switch, the screen-reader text and the version without JavaScript. The default of the
filter is the setting below; the filter wins over the setting.

## The setting

**AccessBay > Settings > General > Use AccessBay pricing styles** (setting key `pricing_skin`, boolean, on by default).
It is in the settings REST route like the others, under `general`.

## Block supports and styles

The block (`accessbay/pricing`) supports colour (background, text, link, button), typography (font size, line height),
spacing (margin, padding, block gap), border (colour, radius, width, style), shadow and minimum height. Border, shadow
and minimum height apply to each card (block.json `selectors`); the rest apply to the wrapper. The block gap becomes
`--accessbay-pricing-gap`. The shortcode gets the same look by default.

- Border and dimension controls need `appearanceTools` in the theme; the shadow control needs `settings.shadow`
  presets in `theme.json`.
- `theme.json` `styles.blocks["accessbay/pricing"]` honours `color`, `typography` (font size, line height),
  `spacing.margin`, `spacing.padding`, `border`, `shadow` and `dimensions.minHeight`.
- `styles.blocks["accessbay/pricing"].spacing.blockGap` prints nothing: WordPress outputs it only for blocks with
  layout support. Use the per-block `css` key instead (WordPress 6.2+):
  `"css": "--accessbay-pricing-gap: 3rem;"`. The block attribute (the editor's spacing control) still works.

Block styles (variations), also usable in the shortcode as `style="..."`:

| Slug | Look |
| --- | --- |
| `default` | Filled card with a light border. |
| `outline` | Transparent card with a heavier border. |
| `minimal` | No card box: a single line under each card. |

```php
register_block_style(
	'accessbay/pricing',
	array(
		'name'       => 'soft',
		'label'      => 'Soft',
		'style_data' => array( 'border' => array( 'radius' => '1.5rem' ) ),
	)
);
```

## Portal and thank-you page
