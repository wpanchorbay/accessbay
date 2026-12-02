---
title: "Hooks"
description: "AccessBay's public actions and filters."
---
AccessBay has two public hooks:

- `accessbay/pricing/skin` (filter, bool, since 1.0.0) turns the pricing table's decoration on or off. See
  [Pricing table styling](/developers/pricing-table-styling/#the-skin-filter).
- `accessbay/release/replaced` (action, since 1.0.0) fires after the file of a release was replaced and the change is
  stored. It is for reading, such as clearing your own cache or telling another system. It cannot change the result.
  The arguments are, in order: the release's uuid (string), the product's id (int), the version (string), the old file's
  SHA-256 (string), the new file's SHA-256 (string) and whether the replace was forced (bool). The public update files
  are written after it fires, so don't read them in your callback. See
  [Replace the file of a release](/guide/products/#replace-the-file-of-a-release).

The add-on filters that Pro uses are described under [Extension points](/developers/extension-points/). Every other
action and filter is internal.

The plugin registers WordPress actions and filters for its own use, and you may find their names in the code. They can
change or disappear in any release without notice, so don't build on them. The [REST API](/developers/rest-conventions/)
is the supported way to integrate.
