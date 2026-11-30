---
title: "Beta releases (Pro)"
description: "Ship a release to beta testers first, then move the same package to every site."
---
:::note[AccessBay Pro, not released yet]
Beta releases are part of AccessBay Pro, which is in development. This page describes how they work in the coming
release. Without Pro, AccessBay offers the stable channel only, exactly as before.
:::

With AccessBay Pro active, a release can go to the **Beta** channel first. Only sites that opt in to beta are offered
it. When it has been tested, you move it to **Stable**, and every site is offered the very same package. To see which versions
your sites run, use the [Versions report](/guide/pro-versions-report/).

## Upload a beta release

On a product's **Releases** tab, choose **Beta** as the channel when you upload, then publish the release. From the
command line:

```sh
wp accessbay releases upload <product-id> my-plugin-1.2.0-beta.1.zip --channel=beta
wp accessbay releases publish <release-uuid>
```

Without Pro, the Beta channel is not offered, and the command refuses `--channel=beta` with
`Refused: channel_not_offered` and the channels the site offers.

## Which sites get a beta release

- A **stable** site is offered the newest stable release only. It is never offered a beta release.
- A **beta** site is offered the newest release of beta and stable together, by version. So a beta site on
  `1.2.0-beta.1` moves to `1.2.0` once `1.2.0` is on either channel.

A site opts in to beta in one of two ways. The licence screen that the AccessBay SDK adds to your plugin has a
**Receive beta updates** switch. Or, in your plugin's code, set the `{PREFIX}_CHANNEL` constant or the
`{prefix}_channel` option to `beta`. If the constant is set, the switch is locked and says so. There is no per-licence
setting.

## Move a release to stable

On a product's **Beta** tab, find the release and choose **Move to stable**, then confirm the version. From the command
line, run it as a user who may publish releases:

```sh
wp --user=admin accessbay releases promote <release-uuid>
```

Moving a release changes only its channel. The package, its SHA-256 checksum and its signed manifest stay the same, so
nothing is rebuilt or signed again, and sites that installed it from beta keep a copy that still verifies. The move is
recorded in the audit log with the user and the time.

### Only a release version moves

A release whose version is a pre-release, such as `1.2.0-beta.1` or `1.2.0-rc.1`, stays on beta: the version is written
inside the package and its signature, so it can't be renamed, and stable sites must not be offered a pre-release.

To ship a tested beta to everyone, upload the same code with a release version (`1.2.0`) to beta, let your testers
confirm it, and move that release to stable. Or upload `1.2.0` to stable directly.

### When a move is refused

- **Only a published beta release that hasn't been withdrawn can be moved.** A draft, a withdrawn (yanked) release,
  or one already on stable is refused. Reload the releases and try again.
- **Moved to stable, update file pending.** The release is now stable, but the stable update file was not refreshed.
  The screen tells you to ask someone with server access to run `wp accessbay releases repoint <product-id>`.
- **This release has a pre-release version.** See [Only a release version moves](#only-a-release-version-moves).

There is no move back to beta. To stop offering a release, withdraw (yank) it on the Releases tab, or publish a newer
one.
