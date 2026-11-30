---
title: "Extension points"
description: "How other plugins can extend AccessBay, today and later."
---
AccessBay has no public extension points for third-party plugins yet. The only plugin that extends it is AccessBay Pro,
which uses the surface listed [below](#accessbay-pro).

Internally, AccessBay is built from modules that add their own REST routes, settings, health checks and background
jobs through shared contracts. Those contracts are not a public API: they can change in any release, and a third-party
plugin that uses them may break on update.

Today, integrate through the [REST API](/developers/rest-conventions/), which is versioned (`accessbay/v1`) and
documented route by route in the [API reference](/api/). Public extension points, with the same care for
compatibility, are coming in a later release and will be listed here.

## Email templates

Every AccessBay email is a template that the outbox renders when it sends, not when the email is queued. The contract
is internal in 1.0: AccessBay Free's own modules register templates, and neither AccessBay Pro nor a third-party
plugin can add one yet. It is written down here because it is the shape an add-on template will take, and it will not
change once one ships.

### MailTemplate (version 2)

`AccessBay\Platform\Application\Mail\MailTemplate` has five methods:

- `id(): string` — the template's id, stored on the email (at most 64 bytes), such as `licence_delivered`.
- `subject(): string` — the fixed subject line, with no order or buyer data. It is stored on the email when it is
  queued (the first 150 characters), so the email log and the privacy export can show it. The subject the template
  renders may name the buyer; that one is never stored.
- `version(): string` — stored on the email (at most 32 characters). Raise it when the wording or the data the
  template reads changes.
- `category(): MailCategory` — what kind of email it is (below).
- `render( string $recipient, array $context, Fields $fields ): MailMessage` — builds the email from the stored
  context, which holds references (an order id, a licence id), never the secret itself: a licence key or a sign-in
  link is read and written into the email only at send time. `Fields` carries the shop owner's wording for named
  fields. The Emails screen saves that wording, and the outbox passes it to `render()` as `Fields`; a template with no
  saved wording gets `Fields::none()` and uses its defaults.
  A `\RuntimeException` from `render()` counts as a failed attempt and is retried; any other exception holds the
  email, and the email log says why.

The outbox renders each attempt in the language recorded on the email when it was queued (`switch_to_locale()`, then
the previous language is restored), so a retry is written in the same language as the first attempt. If reading
`subject()` or `version()` throws while an email is queued, the email is still queued, with no stored subject, version or language, and it is then written in the language
WordPress uses when it is sent.

AccessBay Free comes with six templates:

- `transactional`: the licence key email (`LicenseDeliveryMail`), the portal sign-in and account-link emails
  (`PortalLinkMail`), the notice that purchases were added to an account (`ClaimNoticeMail`), the abuse notice
  (`AbuseNoticeMail`) and the site-change request email (`SiteChangeRequestMail`).
- `ReleaseMail`, the new-version email. Its first-release kind is `transactional`, and its new-version kind is `service`
  and carries a stop link.

AccessBay Pro adds none.

### Variables an editable template declares

Every registered `MailTemplate` appears on the Emails screen (AccessBay > Emails) and takes the owner's subject, intro
and closing, with the store's tags `{{store.name}}`, `{{store.support_email}}` and `{{store.address}}`. A template that
also implements `AccessBay\Platform\Application\Mail\EditableMailTemplate` adds its own variables:

- `variables(): list<MailVariable>` — each has a `name` (lower-case letters, digits, dots and underscores, such as
  `order.number`), a `label` the screen shows, a fixed `sample` for the preview and a `VariableKind` (`Text`, `Money`,
  `Date` or `Url`). A `Url` variable is not offered in the subject. There is no secret kind: a key or a download link
  is never insertable into the owner's wording.
- `variable_values( string $recipient, array $context ): array<string, string>` — the values for a real email, by tag
  name, read from the stored references. A tag missing here is written as nothing.
- `sample_blocks(): list<Block>` — the body of the preview, built from the samples only. It never loads an order, a
  customer or a key, and holds no working link.

Saving refuses a tag that is not among the store's tags and the template's own, and names it. The preview and the test
send use the samples. Overrides are stored in `{prefix}accessbay_mail_templates`, one new row per save. The contract is
internal in 1.0 (see above): AccessBay Free's own modules register templates and AccessBay Pro adds none.

### Categories

`AccessBay\Platform\Application\Mail\MailCategory` has three cases, and the suppression list is judged by them:

- `transactional` — an email the buyer needs for something they did (a licence key, a sign-in link). Only a hard
  bounce or a manual suppression stops it; an unsubscribe or a complaint does not.
- `service` — a notice about the buyer's licences that they did not just ask for, such as a licence expiry reminder.
- `marketing` — anything promotional.

A hard bounce or a manual entry stops every category; a complaint or an unsubscribe stops `service` and `marketing`.
Pick the narrowest category that is true: a promotional line inside a `transactional` email still reaches an address
that unsubscribed.

### OutgoingMessage

`render()` returns a `MailMessage` (recipient, subject, text). To send an HTML part too, return an
`AccessBay\Platform\Application\Mail\OutgoingMessage`, which extends it with a nullable `html` part, extra `headers` and
the `category`. The outbox hands every provider an `OutgoingMessage`; a plain `MailMessage` becomes a text-only one.
The outbox always sets the category from the template's `category()`. Extra headers are not sent by any provider in
1.0.

- With `html` null, every provider sends exactly the plain-text email it sends today. AccessBay's own templates
  return text only in 1.0.
- With `html` set, the API providers (Brevo, Resend, Postmark, SMTP2GO, ZeptoMail, Mailgun, Twilio SendGrid) send both
  parts in their own HTML and text fields, and the SMTP provider sends a `multipart/alternative` email.
- With `wp_mail`, the HTML part is guaranteed and the text part is best effort. AccessBay sends the HTML as the body
  with `Content-Type: text/html` and adds the text part as PHPMailer's `AltBody` from a `phpmailer_init` callback that
  lives only for that one call. An SMTP plugin that replaces `wp_mail()`, or sends without PHPMailer, may drop the text
  part and deliver the HTML part alone.

## Styling the customer portal and the thank-you panel

The customer portal and the order thank-you panel are small apps that AccessBay draws inside one element each. What a
theme or a site may rely on:

| Public | What it is |
|---|---|
| `.accessbay-portal` | The portal's root element (the `[accessbay_portal]` shortcode and the block). |
| `.accessbay-thankyou` | The thank-you panel's outer element on the order-received page. |
| `--accessbay-accent` | The accent: buttons, links and selected states. Unset, the portal keeps its default blue. |
| `--accessbay-accent-text` | The text colour on the accent. Unset, the browser picks black or white where it supports `contrast-color()`, white otherwise. |

AccessBay reads the two properties and never sets them, so one rule on `:root`, or on `.accessbay-portal` or
`.accessbay-thankyou`, sets them with no `!important`:

```css
:root {
	--accessbay-accent: #0b6e4f;
	--accessbay-accent-text: #ffffff;
}
```

The same two properties style the [pricing table](/guide/pricing-table/). Both apps use the page's body font and paint
their own light surface, so the text stays readable on a dark theme.

Everything inside these elements is private and may change in any release: class names, the `--wpa-*` properties, the
`wpa:` utility classes and the markup. Do not target them in a theme.

## AccessBay Pro

AccessBay Pro is the one plugin that reaches into AccessBay (Free) today, through the surface below. This section is
the contract between the two.

### Version handshake

- Pro declares the oldest Free it works with (`REQUIRES_FREE` in `accessbay-pro.php`) and compares it with the
  **public constant `AccessBay\PLUGIN_VERSION`**, which Free defines when its main file loads and keeps defined.
- When Free is missing or older than that, Pro stands down. It registers no hook, adds nothing to Free, shows an admin
  notice and never fatals. Pro registers all its hooks from one gate on `plugins_loaded` priority 0, so a hook added
  later inherits the stand-down.
- The check is one-directional. Pro checks Free; Free does not check Pro. Free keeps a public item for one minor
  version after deprecating it, which is what lets an older Pro keep working. The first time Free removes a public item
  that a released Pro uses, add a minimum-Pro check in Free or a maximum-Free check in Pro.
- The Free/Pro version matrix suite (`47-pro-matrix.sh`) simulates upgrading in either order with a copy of Pro that
  needs a newer Free. It does not perform a real plugin update.

### Free names Pro may use

Anything else in AccessBay is internal. Pro's tests fail on a `AccessBay\` name that is not listed here, so adding a
name is a reviewed change to this list.

- `AccessBay\PLUGIN_VERSION` — the version handshake above.
- `AccessBay\Platform\Application\Database\Connection` — the database connection a migration runs on.
- `AccessBay\Platform\Application\Migrations\Migration` — a numbered migration.
- `AccessBay\Platform\Application\Migrations\MigrationSet` — one plugin's migrations under its own slug.
- `AccessBay\Platform\Application\Migrations\Step` — one step of a migration.
- `AccessBay\Platform\Application\Migrations\DdlStep` — a step that runs table DDL.
- `AccessBay\Platform\Application\Migrations\CreateTable` — a table definition.
- `AccessBay\Platform\Application\Migrations\AlterTable` — a step that adds a column when it is missing.
- `AccessBay\Platform\Infrastructure\Migrations\InnoDbTables` — the shared check that a migration's tables exist and are
  InnoDB. It lives under `Infrastructure` for now; it moves to `Platform\Application\Migrations` in a later release.
- `AccessBay\Platform\Presentation\Admin\PluginActionLinks` — the "Manage" and "Support" links on a plugin's row on the Plugins screen. Support opens wpanchorbay.com/support.
- `AccessBay\Plugin` — only the scaffold marker constant; removed with Pro's placeholder class.
- `AccessBay\Licensing\Application\Activations` — the activation counts per plugin version, for Pro's versions report.
- `AccessBay\Platform\Presentation\Rest\AddOnRoutes` — the add-on route manifest an add-on returns from `accessbay/rest/add_ons`.
- `AccessBay\Platform\Presentation\Rest\AddOnRoute` — one route in that manifest.
- `AccessBay\Platform\Presentation\Rest\HttpMethod` — the method of an add-on route.
- `AccessBay\Delivery\Presentation\ReleasePromoter` — moves a published beta release to stable, for Pro's promote
  route. Its refusals are catalogued errors (`accessbay_release_not_found`, `accessbay_release_not_promotable`,
  `accessbay_release_prerelease_version`) that Free's REST layer answers.

### Admin app and WP-CLI Pro uses

- The `accessbay-admin` script and style handle, and the `window.accessbay` global that script sets. Pro's admin script
  (`accessbay-pro-admin`) bundles none of the admin app: it declares `accessbay-admin` as a dependency, so WordPress prints
  it after Free's. Pro enqueues it on the `admin_enqueue_scripts` hook, on AccessBay's admin page only.
- The `wp accessbay releases` parent command. Pro adds `wp accessbay releases promote` under it; WP-CLI holds that
  command until Free registers the parent, whichever plugin loads first.

### Free hook Pro uses

- `accessbay/platform/migration_sets` (filter) — Pro appends its `MigrationSet`. Free reads the filter in its
  `plugins_loaded` priority 1 schema upgrade, so a plugin must register its callback by priority 0.
- `accessbay/delivery/release_channels` (filter) — Pro adds the `beta` channel (`latest-beta.json`).
- `accessbay/rest/add_ons` (filter) — Pro adds its routes' manifest (`/pro/...`, operation ids `pro*`).
