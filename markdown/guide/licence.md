---
title: "Licence"
description: "The licences AccessBay and its client SDK are released under, what they mean for plugins you build with the SDK, and how to get the source."
---
AccessBay's plugins are released under the GNU General Public Licence, version 3 or later (GPL-3.0-or-later). The client SDK that you include in the plugins you sell is released under version 2 or later (GPL-2.0-or-later). This page says what each licence covers and what we have not settled. It is not legal advice.

## The AccessBay plugins

The free AccessBay plugin, the AccessBay Pro plugin, and the code compiled into them are GPL-3.0-or-later. Each plugin's header and `readme.txt` say so.

We chose version 3 because the free plugin bundles Action Scheduler, which is GPL-3.0-or-later and can't be distributed under version 2.

What this means for you as a vendor:

- You may use, modify and redistribute the plugins under the GPL. Anyone who receives a copy may do the same.
- The GPL grants no trademark rights. A redistributed or modified copy can't call itself AccessBay.
- Pro is GPL as well. What you pay for is updates, support, licence-key activation and hosted features, not the right to use the code.

## The client SDK in your own plugins

The SDK is released under GPL-2.0-or-later. We chose the widest GPL variant on purpose: the SDK is embedded in other people's plugins, and a plugin released under any GPL licence can include it. The SDK doesn't bundle Action Scheduler or any Apache-2.0 code, which is why it doesn't need version 3.

The SDK package is meant to be prefixed with Strauss when you include it in your plugin. The [SDK page](/developers/sdk/) has the full steps.

A plugin that includes the SDK is subject to the GPL. When you distribute it, you distribute a combined work, and the whole of it has to go out under terms that are compatible with the GPL. This page is not legal advice. Ask a lawyer how it applies to your own plugin.

## What your buyers see when updates stop

A plugin you sell with the SDK has a licence screen under **Settings** (see the [SDK page](/developers/sdk/#the-licence-screen)).
This is what a buyer sees there when the plugin's licence can't give updates:

- **Updates row.** Beside **Status**, an **Updates** row says why updates stopped, for example "Updates are stopped because
  the seller suspended this licence. They start again on the next check once the suspension is lifted." If you set an
  account page in the SDK config, the row also has an "Open your account" link. The row also shows on a site with no active licence,
  where it tells the buyer to activate a key. On a licensed site where updates work, there is no row.
- **No update on the Plugins screen.** While the seller has suspended the licence, it has been revoked, or it has
  expired and its grace period is over, WordPress is offered no update for the plugin. The licence server sets the
  grace period. The SDK also ends it 7 days after its last successful check with the server; the seller can set
  this from 1 to 30 days. A site that was never activated still sees the update, and
  the Updates row tells it to activate a key.
- **Check again.** Once a key is stored, a **Check again** button asks the licence server now, instead of waiting for
  the next daily check. Use it after renewing a licence or after the seller lifts a suspension. The update row comes
  back when the licence server confirms the licence.

A free product has no licence, so its screen has none of these.

## What your buyers see on a copy or a moved site

The licence screen remembers the address the licence was activated on. When the site's address is different (a clone,
a staging copy, or a moved site), the screen says "the licence was activated on OLD-ADDRESS" and **Deactivate** becomes
two buttons:

- **Free the seat of OLD-ADDRESS** frees the old address's seat, for a site that really moved.
- **Only remove the licence from this copy** removes the key from this site only; the original keeps its licence.

On a site that updated from an SDK beta and has not checked its licence since, the screen does not know the address yet:
it says the address was not recorded and **Deactivate** asks the same way.

A staging site refreshed from the live site (the live database copied over it) is recognised at its next daily
check when it has an activation of its own: it stops using the live site's activation, so deleting the plugin there or
pressing **Deactivate** never frees the live site's seat. Its paid features stay on. Its own seat is freed by
**Deactivate** after its next update, or at any time by removing the staging site in your account.

Deleting the plugin from a copy never frees the original's seat. If the store owner or the customer removed the site
from the licence, paid features turn off and the key is kept: press **Activate** with the field empty to turn them back
on. A refusal that needs the owner (no free seat, a store approval) links to the store's account page. A lapsed
licence cannot activate the site again. To move a licence on purpose, see [Moving a site](/guide/moving-a-site/).

AccessBay itself updates through the SDK as a free product, so its own update screen has no licence and none of this
applies to it; it applies to the plugins you sell with the SDK.

## Where the source is

- **PHP:** the plugin's own PHP files ship in the zip as they are in the repository. Strauss gives the classes of most bundled libraries a prefix. Action Scheduler is the exception: the free plugin bundles it unprefixed. A few development files, such as tests, build configuration, `composer.lock` and the UI demo page, are left out.
- **Admin screens:** the zip carries the compiled JavaScript for the admin screens, without its human-readable source. Putting that source in the zip, through source maps or a link, is planned and has not been done yet.
- **How to get the source today:** each zip is offered for download with a source archive for the same version, as a separate download beside it. If you can't find the archive for the version you hold, write to support@wpanchorbay.com with that version and we send it to you.
- **The repository:** it is private, so it is not a public source link.
