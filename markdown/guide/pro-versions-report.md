---
title: "Versions report (Pro)"
description: "See which versions of your plugin your active sites run, for one product at a time, and open the report for a product from a link."
---
:::note[AccessBay Pro, not released yet]
The Versions report is part of AccessBay Pro, which is in development. This page describes how it works in the coming
release.
:::

With AccessBay Pro active, **Versions** appears in AccessBay's sidebar. It shows, for one product, which versions of
your plugin your active sites run and how many sites run each.

## Read the report

1. Go to AccessBay > Versions.
2. Under **Product**, choose a product. Type part of its name to jump to it. The list shows each product's name and, when
   it has one, its slug.
3. The table lists one row per version: the product, the **Version**, and the number of **Active sites**, the most
   sites first.

A version appears once an active site has reported it. The sites report their plugin version when they activate and
when they check their licence. While no site has reported one, the screen says "No site has reported a version yet".
Until you choose a product, it says "Choose a product".

You need the permission to view reports to open the report. Administrators and shop managers have it. Choosing a product
from the list also needs the permission to manage products. Without it, the screen asks you to open a link with the
product number instead (see below).

## Open the report for a product from a link

A link ending in `#/pro-versions?product=ID` opens the report already set to the product with that number, for example
`/wp-admin/admin.php?page=accessbay#/pro-versions?product=12`. The number must be a whole number of 1 or more.

If the report is already open when you follow a link to another product, the report switches to that product. You don't
need to reload the page.

A link to a product that does not exist, or was deleted, shows "This product doesn't exist or was deleted" with nothing
selected in the picker. Choose a product from the list to carry on.

## When the list is cut

The report reads only the first products of your store into the list. When there are more, the screen says "The product
list is cut" and a link with `?product=ID` still opens any product. A product that is in a link but not in the cut
list shows as "Product ID".

## If something goes wrong

- **"The report could not be loaded":** select **Try again**. If it keeps failing, the site may be busy.
- **"You can't view this report":** your account lacks the permission to view reports. Ask an administrator.
- **"No products yet":** add a product first, then choose it here.
