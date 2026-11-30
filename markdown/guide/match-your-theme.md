---
title: "Match your theme"
description: "Make the pricing table, the customer portal and the thank-you panel look like the rest of your site, with the block's own settings, your theme, or a few lines of CSS."
---
The [pricing table](/guide/pricing-table/) starts as a plain, light design that uses your theme's text colour, font and
button. You can change it in four ways, from the easiest to the most flexible.

## 1. The block's own settings

Select the block in the editor and open the settings panel. You can set:

- **Colour:** background, text, links and the **Buy** button colours.
- **Typography:** font size and line height.
- **Dimensions:** padding, margin and the minimum height of each card.
- **Border and shadow:** colour, width, style and radius, and a shadow. They apply to each card, not to the whole block.
- **Block spacing:** the gap between the cards.
- **Styles:** **Default**, **Outline** and **Minimal**, in the block's sidebar. A shortcode takes the same looks with
  `style="outline"` or `style="minimal"`.

Some controls only show when your theme turns them on. If you do not see **Shadow**, your theme has no shadow presets
(`settings.shadow` in `theme.json`). If you do not see border or dimension controls, your theme has not enabled
`appearanceTools`. A developer can enable them in the theme, or you can use the CSS below.

## 2. Style the block in the Site Editor

With a block theme, one place styles every pricing table on the site:

1. Go to **Appearance > Editor > Styles**.
2. Open **Blocks > AccessBay pricing**.
3. Change colour, typography and spacing there, or open **Additional CSS** to add your own rules.

A theme author can set colour, typography, margin, padding, border, shadow and minimum height under
`styles.blocks["accessbay/pricing"]` in `theme.json`. The gap between cards is the exception: WordPress prints
`spacing.blockGap` only for blocks with layout support, so set it with the block's `css` key (WordPress 6.2 and
later):

```json
{ "styles": { "blocks": { "accessbay/pricing": { "css": "--accessbay-pricing-gap: 3rem;" } } } }
```

The block's own spacing control in the editor works without this.

## 3. Additional CSS (classic themes and the shortcode)

With a classic theme, or for the shortcode, go to **Appearance > Customize > Additional CSS**.

The table reads a small set of CSS custom properties. Set any of them on `.accessbay-pricing` (or higher up, even
on `:root`):

| Property | What it changes |
| --- | --- |
| `--accessbay-accent` | The accent: the highlighted card's border, and the "Most popular" label and selected term fill. |
| `--accessbay-accent-text` | The text on an accent fill. Leave it unset and the browser picks a readable colour. |
| `--accessbay-pricing-gap` | The gap between cards. |
| `--accessbay-pricing-card-min-width` | How narrow a card may get before the grid wraps. |
| `--accessbay-pricing-card-padding` | The space inside a card. |
| `--accessbay-pricing-card-background` | A card's background. |
| `--accessbay-pricing-card-border-color` | A card's border colour. |
| `--accessbay-pricing-card-border-width` | A card's border width. |
| `--accessbay-pricing-card-radius` | A card's corner radius. |
| `--accessbay-pricing-card-shadow` | A card's shadow. |

The accent properties are shared across AccessBay: the customer portal and the thank-you page read the same two.

### Example: a brand-coloured table

```css
.accessbay-pricing {
	--accessbay-accent: #1d4ed8;
	--accessbay-accent-text: #fff;
	--accessbay-pricing-card-radius: 1rem;
	--accessbay-pricing-card-shadow: 0 8px 24px rgb(0 0 0 / 0.08);
}
```

### Example: a flat table with wide cards

```css
.accessbay-pricing {
	--accessbay-pricing-card-background: transparent;
	--accessbay-pricing-card-border-width: 0;
	--accessbay-pricing-card-min-width: 18rem;
	--accessbay-pricing-gap: 2rem;
}
```

For anything the properties do not cover, style the classes listed in the
[developer page](/developers/pricing-table-styling/). Every AccessBay rule is as weak as a single class, so a rule of
your own with one class wins, as long as it comes later on the page. When the page itself holds the table (a block or
the shortcode in the page or post content), AccessBay's styles load in the page head, before Additional CSS, so a
one-class rule there wins. When the table sits somewhere else, such as a widget or a template, its styles load at the
bottom of the page, after Additional CSS. Then start your selector with `.wp-block-accessbay-pricing` or `body` (for
example `body .accessbay-pricing__card`), which makes it stronger, so it wins in any order.

## 4. Turn the AccessBay look off

If your theme should style everything, turn the AccessBay look off. The table keeps its layout (the cards in a grid,
the term switch, the version without JavaScript) and loses only its decoration.

- In **AccessBay > Settings > General**, switch off **Use AccessBay pricing styles**. This changes the default for
  the whole site.
- A developer can set it in code with the `accessbay/pricing/skin` filter, which wins over the setting. See the
  [developer page](/developers/pricing-table-styling/).

## Portal and thank-you page

The customer portal (the page with the `[accessbay_portal]` shortcode or block) and the panel on the order-received
page are apps, so they keep their own layout. Three things follow your site:

- **Font.** They use your theme's body font, not the one AccessBay uses in the admin.
- **Accent.** The buttons, links and selected items use `--accessbay-accent`, and the text on them
  `--accessbay-accent-text`. Set them once and the pricing table, the portal and the thank-you panel change together.
  Without them, the portal keeps its default blue.
- **Readability.** Both draw their own light surface with dark text, so they are readable on a dark theme, where you see
  a light panel on the dark page.

To change the accent, add this to **Appearance > Customize > Additional CSS** (or **Appearance > Editor > Styles >
Additional CSS** on a block theme):

```css
:root {
	--accessbay-accent: #0b6e4f;
	--accessbay-accent-text: #ffffff;
}
```

Pick an accent that has enough contrast with its text colour (4.5:1 for normal text) and with the white panel. If you
leave out `--accessbay-accent-text`, a browser that supports `contrast-color()` picks black or white for you.

Class names and everything else inside the portal and the thank-you panel can change in any update, so a theme should
not style them.
