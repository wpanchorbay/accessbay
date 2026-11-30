---
title: "Activity"
description: "The Activity screen shows every request to your licensing routes, every package download and every change made in AccessBay, with filters and a CSV download. Who can open it and how long rows are kept."
---
The **Activity** screen is the record of what happened on your store: who called your licensing routes, who downloaded
a package, and who changed what. It is in AccessBay Free and in Pro, under **System** in the menu.

## Who can open it

Only users with the `accessbay_view_activity` capability. Administrators have it by default. The shop manager role
does not, and the menu item is hidden for anyone without it. Rows show each visitor's **full IP address**, so give the
capability only to people who may see it. Every time someone opens a page of a log or downloads a file, AccessBay
writes a row in the Audit tab (who, which log and which filters).

## The three tabs

- **Requests:** every call to a licensing route (activations, checks for updates, and so on), with the time (UTC), the
  request, the status, the IP address, the user agent and the licence, product, site and customer it resolved to.
- **Downloads:** every package download, with the product, the version, the IP address, the user agent and the same
  links to a licence, customer and site.
- **Audit:** who changed what in AccessBay: the time, the user, the action, what it was done to, where it came from
  and the detail.

Rows are newest first.

## Filters

Each tab filters by **Licence ID**, **Customer ID**, **Product ID**, **Site ID**, **IP address** and a date range
(**From** and **To**). The Audit tab has only the date range, because its rows are not tied to a licence, customer,
product, site or address. Filters apply together: a row must match all of them. The IP address matches exactly.
Choose **Apply filters** to use them and **Clear filters** to remove them.

The filters are kept in the page address, so you can copy the link to send a view to a colleague, and the browser's
Back button returns to the previous filters. Switching tab keeps the filters that tab also has.

## Pages

Each page shows 50 rows. Use **Next** and **Previous** to move; there are no page numbers. While a page loads you see
a placeholder, an empty page says how far back the log goes, and an error shows the message AccessBay gave, with a
way to try again.

## What the IP column shows

New rows store the full address. Rows written before 1.0.0 only kept a shortened one (the last part replaced by zero,
such as `203.0.113.0`); they are marked "shortened, saved before 1.0.0" and cannot be recovered. A long user agent or
detail is cut to one line; hover it, or move to it with the keyboard, to read all of it.

## Download CSV

**Download CSV** saves every row that matches the filters on the tab; with no filter, that is everything inside the
retention period. Large logs are fetched in steps and the screen counts the rows as it goes, so nothing is cut off.
Choose **Cancel** to stop; no file is saved then, or if any step fails (the screen shows the error with **Retry**).
One file holds at most 1,000,000 rows, the limit of a spreadsheet; if more match, AccessBay says so and gives the time
to continue from. The file is named `accessbay-<log>-<date>-<time>.csv`, is UTF-8 and opens in Excel, LibreOffice and
Google Sheets. It contains full IP addresses, so store it as personal data. Only users who may open Activity
(administrators by default) can export, and every export is recorded in the Audit tab.

## How long rows are kept

Each log has its own retention under **Settings** (see [Plugin settings](/guide/plugin-settings/)): by default 90 days
for Requests and Downloads and 365 days for Audit; 0 keeps everything. Older rows are deleted and are not in the
screen or the CSV. The Downloads and Audit logs are pruned once a day. The Requests log prunes itself as requests
arrive and also keeps at most the **Request log size** setting (100,000 rows by default), oldest first. See also [Privacy](/guide/privacy/).

For scripts, the same data is available through the REST routes in the [developer reference](/developers/rest-conventions/).
