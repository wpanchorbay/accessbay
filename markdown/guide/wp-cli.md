---
title: "WP-CLI commands"
description: "Every wp accessbay command with its options, for products, prices, customers, licences, releases, signing keys, background jobs, health checks and trusted proxies."
---
AccessBay adds one command group, `wp accessbay`, with a subcommand for each area below. Run
`wp help accessbay <group> <command>` to see the same options on the command line.

Commands that print a licence key or a recovery key print it in plain text. Keep that output out of logs and shared
terminals.

Where `products create`, `prices add` and `customers create-guest` create a record, `--format=ids` prints the bare id, for use in scripts. `licenses issue` has no `--format`.

## products

| Command | What it does |
|---|---|
| `wp accessbay products create` | Creates a product and its admin page, and prints the product id. |
| `wp accessbay products list` | Lists the newest 200 products that have an admin page. |
| `wp accessbay products get <id>` | Shows one product. |
| `wp accessbay products update <id> --access=<access>` | Changes who may download the product. |
| `wp accessbay products activate <id>` | Activates a draft product so it is sold. An archived product is refused. |
| `wp accessbay products archive <id>` | Archives a product, which stops it being sold. |

Options for `create`:

- `--type=<type>`: `plugin`, `software` or `digital`. A `plugin` also needs `--main-file` and `--update-uri-host`.
- `--slug=<slug>`: lower-case letters, digits and inner hyphens.
- `--main-file=<file>`: a plugin's main file, as `dir/file.php`.
- `--update-uri-host=<host>`: the host of the plugin's `Update URI`, in lower case.
- `--name=<name>`: the shown name. The default is the slug.
- `--status=<status>`: `draft` (the default, not sold) or `active` (sold at once).
- `--access=<access>`: `licensed` (the default, downloaded with a licence) or `public` (anyone can download the newest
  release without a key). See [Free products](/guide/free-products/).
- `--format=<format>`: `text` (the default), `json` or `ids`.

`list` and `get` take `--format`: `table` (the default), `json`, and for `list` also `csv` and `yaml`.

`update` takes `--access=licensed` or `--access=public`. The change counts from the next request and is audited.

Example:

```bash
wp accessbay products create --type=plugin --slug=my-plugin --main-file=my-plugin/my-plugin.php --update-uri-host=updates.example.com --status=active
```

## prices

| Command | What it does |
|---|---|
| `wp accessbay prices add` | Adds a one-time price to a product and prints the price id. |
| `wp accessbay prices list --product=<id>` | Lists a product's prices. |

Options for `add`:

- `--product=<id>`: the product's id.
- `--amount=<minor>`: the price in minor units (1900 is 19.00 USD).
- `--currency=<code>`: a current ISO 4217 code, such as `USD`.
- `--seats=<n>`: the sites the licence may be active on, 1 to 100000.
- `--days=<n>`: the licence length in days, 1 to 36500.
- `--name=<name>`: the shown name. The default is "N seat(s), N days".
- `--format=<format>`: `text` (the default), `json` or `ids`.

`list` takes `--format`: `table` (the default), `json`, `csv` or `yaml`.

```bash
wp accessbay prices add --product=3 --amount=1900 --currency=USD --seats=1 --days=365
```

## customers

`wp accessbay customers create-guest --email=<email>` finds or creates the guest customer for an email address and
prints the customer id. Running it again with the same address returns the same customer and changes nothing. It
takes `--format` (`text`, `json` or `ids`).

## licenses

`wp accessbay licenses issue --customer=<id> --price=<id>` creates a manual order for a customer and a price, records
its payment, issues its licences and prints each key. The delivery email is queued as for any paid order.

- `--customer=<id>`: an existing customer's id.
- `--price=<id>`: the price to sell. Its amount is the order's.
- `--qty=<n>`: the number of units, each its own licence. The default is 1.
- `--reference=<ref>`: makes the call safe to repeat. The same reference returns the same order. A repeat prints the keys
  of the licences the order still holds.

The command exits with an error when a unit failed or waits for a retry, or when no licence was issued. The keys of
the units that were issued are still printed.

## releases

| Command | What it does |
|---|---|
| `wp accessbay releases upload <product-id> <zip>` | Checks a release zip and stores it unpublished. |
| `wp accessbay releases publish <release>` | Signs and publishes a release, updates the product's `latest.json`, then loads the published update file several times and warns if an answer differs. |
| `wp accessbay releases yank <release>` | Yanks a published release and points `latest.json` at the newest one left. |
| `wp accessbay releases replace <release> <zip>` | Replaces the file of a release with a corrected zip of the same version. |
| `wp accessbay releases resign [<product-id>]` | Signs the manifest of every published, unyanked release again with the current signing key. |
| `wp accessbay releases repoint <product-id>` | Writes the product's `latest.json` again from its newest published, unyanked stable release. |
| `wp accessbay releases advise` | Adds, changes or retires a release advisory. |
| `wp accessbay releases advisories <product-id>` | Lists a product's release advisories, newest first. |

`upload` reads the version, requirements, readme and changelog from inside the zip. The zip's one top-level folder must
be the product's slug. `--channel=<channel>` is `stable` (the default), or `beta` on a site where an add-on such as
AccessBay Pro offers the beta channel. A release is identified by its uuid.

`resign` is for after `wp accessbay keys promote` or `keys demote`. Leave the product id out to cover every product. It
is safe to run again.

`repoint` is for when a publish or a yank stopped before `latest.json` was written. It is safe to run again.

`advise` options:

- `<product-id>`: the product to add an advisory to.
- `--update=<advisory>`: the advisory's uuid, to change the fields you give.
- `--retire=<advisory>`: the advisory's uuid, to retire it.
- `--kind=<kind>`: `info`, `upgrade_recommended`, `deprecated`, `end_of_life`, `security` or `known_issues`.
- `--severity=<severity>`: `low`, `medium`, `high` or `critical`. Required for `security`.
- `--message=<message>`: plain text, at most 500 characters.
- `--policy=<policy>`: `allow`, `acknowledge` or `block`. The default is `acknowledge` for a high or critical security
  advisory, otherwise `allow`.
- `--min-version=<version>`: the lowest version covered, included. The default is any.
- `--max-version=<version>`: the highest version covered, included.
- `--fixed-in=<version>`: the version that fixes it.
- `--cve=<id>` and `--ghsa=<id>`: a CVE or GitHub advisory id.
- `--link=<url>`: an https link with more.
- `--effective-from=<time>`: ISO 8601, in UTC without an offset. The default is now.
- `--sunset-at=<time>`: ISO 8601, in UTC without an offset. From then on the policy counts as `block`.

`advisories` takes `--active` to leave out retired advisories and `--format` (`table`, `json`, `csv` or `yaml`). See
[Release advisories](/guide/release-advisories/).

### Replace a release's file

`wp accessbay releases replace <release> [<zip>] [--file=<file>] [--check] [--force --reason=<text>] [--yes]`

- `<zip>`: the corrected package. Give exactly one of `<zip>` and `--file`. Its version must be the release's version.
- `--file=<file>`: instead of a zip, the uuid of an earlier file of this release (the old file named in the audit log). This puts it back, with the same checks.
- `--check`: prints the stored and new hashes, the verdict, what was found and any requirement that changes. Nothing is written.
- `--force`: replace although the version may have been used. Needs `--reason=<text>`, 10 to 500 characters, kept in the audit log. Shell access takes the place of the password.
- `--yes`: don't ask for confirmation.

A draft is replaced freely. A published release is replaced without `--force` only when its records show no sign of use. Some refusals cannot be forced. See [Replace the file of a release](/guide/products/#replace-the-file-of-a-release). If the command says the public files are not up to date, run it again with the same zip, or run `releases repoint <product-id>`.

## keys

These commands manage the site's secret and its signing keys. See [The secret key](/guide/secret-key/) for what they
protect.

| Command | What it does |
|---|---|
| `wp accessbay keys show` | Shows the secret source, the key ids and the public signing key to paste into client plugins. |
| `wp accessbay keys init` | Creates the secret key file when no secret exists. It never replaces a secret. |
| `wp accessbay keys recovery` | Prints the recovery key of the current secret to standard output. |
| `wp accessbay keys restore` | Creates the key file from a recovery key read from standard input. |
| `wp accessbay keys rebind` | Copies a key file that is bound to another host to this site. |
| `wp accessbay keys rotate` | Re-encrypts and re-hashes every record under the current key id. |
| `wp accessbay keys publish` | Records the keys held now as the published list. |
| `wp accessbay keys prepare-next` | Makes the next signing key if there is none and adds it to the published list. |
| `wp accessbay keys promote` | Makes the next signing key the current one and makes a new next key. |
| `wp accessbay keys demote` | Undoes the last promote. |
| `wp accessbay keys export` | Prints the signing key bundle to standard output. |
| `wp accessbay keys import` | Restores the signing keys from a bundle read from standard input. |

Options and notes:

- `init --force-new --yes`: creates a new secret even though sealed records exist under one nobody holds. Those records
  become unreadable.
- `recovery`: write the output outside the web root and move it offline, for example
  `( umask 077; wp accessbay keys recovery > ~/ab-recovery.txt )`.
- `restore --force`: skips the check that the key belongs to this site, for a site moved in from another host. Read the
  recovery key from a file: `wp accessbay keys restore < ~/ab-recovery.txt`.
- `rebind --yes`: confirms the copy; without it nothing changes. Use it after the database host, database name or table
  prefix changed, or when the database was copied from another install, and Site Health says the key file is bound
  elsewhere. The secret does not change and the old file stays where it is. `--force` also copies a file whose key id
  the sealed records do not use.
- `rotate --generate`: makes a new key file secret first. The old one stays as a `.previous` copy until every record has
  moved.
- `publish --force --yes`: replaces a list that was already recorded. It says what it will overwrite and asks first;
  `--yes` answers the question. Without `--force`, `publish` refuses when a list is already recorded.
- `prepare-next`: clients pin the next key before it is promoted.
- `promote --yes` and `demote --yes`: answer the confirmation. Ship the next key in your client plugins first, and run
  `wp accessbay releases resign` after either command.
- `export`: the seeds in the bundle stay sealed under the current secret. Keep the bundle with your database backup, and
  write it outside the web root: `( umask 077; wp accessbay keys export > ~/ab-signing-keys.json )`.
- `import --replace --yes`: replaces the signing keys and the published list this site holds. Without `--replace`,
  `import` is refused when the site already holds other signing keys. Restore the secret first. Clients that pinned
  this site's keys refuse what it signs afterwards.

## jobs

- `wp accessbay jobs run` runs every job now: the poller (event deliveries, the webhook inbox and the email outbox) and
  event pruning. `--job=<hook>` runs only the job with that hook, for example `accessbay/jobs/poll`.
- `wp accessbay jobs list` lists the jobs with their interval.

## health

`wp accessbay health` runs every health check and prints the results. It exits with status 1 when any check is
critical. `--cached` prints the stored results without running anything, and `--format` is `table` (the default) or
`json`. See [Health checks](/guide/health-checks/).

## proxies

- `wp accessbay proxies show` prints the Cloudflare address ranges AccessBay uses, and their date.
- `wp accessbay proxies refresh` fetches Cloudflare's current ranges and stores them. An empty or malformed answer is
  refused and the previous list stays. Nothing refreshes the list automatically.

## Import from an older licence system

`wp accessbay bridge import <bridge>` copies the licences and activations of an older licence system into AccessBay.
`<bridge>` is the id of the connector for that system. There is no screen or REST route for it.

- `--dry-run` writes nothing and prints the report the import would give. `--format` is `table` (the default) or `json`.
- A real run works in live mode only. In test mode it stops before it reads or changes anything. A dry run works in both
  modes.
- You can run it again after an interruption, or when the old system has new licences. A licence already imported is
  left as it is. Keys are kept exactly as the old system holds them, and the report lists them as waiting for rotation.
- A licence whose WooCommerce order has the status Refunded is imported as revoked. It is never usable, and its child
  keys are revoked with it. A partial refund changes nothing. A licence refunded after its import is revoked by the next
  run. The report counts the revoked licences (on a dry run, how many would be).
- A refunded licence that belongs to a family is left as it is when the refund of every key in the family is not
  confirmed. The report names it with the reason `child_not_refunded` or `parent_refunded`, and says that the key may
  still work. `child_not_imported` means a child key is not imported yet: the licence stays unusable and is revoked once
  the child is imported. Decide these by hand, then run the import again.
- A licence whose order is missing or in the trash is held back, and so is a licence the connector cannot hand over.
  The report says why. Fix it in the old system, then run the import again.

AccessBay hides License Server's tab on the WooCommerce My Account page only after a real run finishes with no problem
left in the report and every old key is checked as held by AccessBay. A run that stops early, or a run that leaves
anything out, leaves the tab in place as **Older licences**.
