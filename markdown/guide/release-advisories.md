---
title: "Release advisories"
description: "Warn about a version of your software, ask buyers to acknowledge it, or block it, with WP-CLI or the REST API."
---
A release advisory is a note on a range of one product's versions. It says what is wrong with those versions, and what
AccessBay should do when someone asks for one of them.

There is no admin screen for advisories in 1.0. You manage them with [WP-CLI](/guide/wp-cli/#releases) or the REST
API.

## What an advisory holds

- A **kind**: `info`, `upgrade_recommended`, `deprecated`, `end_of_life`, `security` or `known_issues`.
- A **severity** (`low`, `medium`, `high` or `critical`), required for a `security` advisory.
- A **message**: plain text, at most 500 characters, with no `<` or `>`.
- A **version range**: a lowest and a highest version, both included. Leave the lowest out to cover every version up to
  the highest.
- An optional fixed-in version, CVE or GHSA id, link (https only), start time and sunset time.
- A **policy**, described below.

## The policy

| Policy | What happens to a covered version |
|---|---|
| `allow` | Nothing. The advisory is a note. This is the default, except as the next row says. |
| `acknowledge` | A download of that exact version is refused until the request carries the acknowledgement of the advisory's current revision. This is the default for a `security` advisory of high or critical severity. |
| `block` | The version can't be downloaded. |

If you set a sunset time, the advisory counts as `block` from that time on.

Automatic updates (`latest.json` and the SDK) skip a version that is blocked or needs an acknowledgement. An update
never asks anyone to acknowledge anything. The portal's latest download skips only blocked versions; a version that
needs an acknowledgement asks the buyer for it.

A buyer's Downloads page in the customer portal lists the newest 25 versions of a product with the advisory in force.
Asking for a version that needs an acknowledgement, without one, is refused with a message that says so.

Changing an advisory raises its revision, so an acknowledgement given for an older revision is refused. Every
change is audited.

## Create, change and retire

With WP-CLI:

```bash
wp accessbay releases advise 12 --kind=security --severity=high --max-version=1.4.1 --fixed-in=1.4.2 --message="Update to 1.4.2."
wp accessbay releases advise --update=<advisory-id> --policy=block
wp accessbay releases advise --retire=<advisory-id>
wp accessbay releases advisories 12
```

Every option is listed in the [WP-CLI reference](/guide/wp-cli/#releases).

With the REST API, the routes are `POST /products/{id}/advisories/create`, `POST /products/{id}/advisories/list`,
`POST /advisories/{id}/update` and `POST /advisories/{id}/retire`. See the API reference for their fields.

A retired advisory stays in the list, no longer applies to any version, and can't be changed.
