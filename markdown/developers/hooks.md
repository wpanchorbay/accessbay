---
title: "Hooks"
description: "AccessBay's public actions and filters."
---
AccessBay has one public hook:

- `accessbay/pricing/skin` (filter, bool, since 1.0.0) turns the pricing table's decoration on or off. See
  [Pricing table styling](/developers/pricing-table-styling/#the-skin-filter).

The add-on filters that Pro uses are described under [Extension points](/developers/extension-points/). Every other
action and filter is internal.

The plugin registers WordPress actions and filters for its own use, and you may find their names in the code. They can
change or disappear in any release without notice, so don't build on them. The [REST API](/developers/rest-conventions/)
is the supported way to integrate.
