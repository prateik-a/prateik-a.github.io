# Privacy Policy — Maps Lists to GeoJSON

Last updated: 15 December 2026

Maps Lists to GeoJSON is a Chrome extension that displays your Google Maps
saved lists and saves them as GeoJSON files. This policy explains what the
extension does with your data. In short: it stays on your computer.

## What the extension accesses

- **Your Google Maps saved lists.** The extension reads the list data that your
  own Google Maps tab loads while you are signed in, and calls Google Maps' own
  list endpoint to read the places in a list when you download or search it.
  This is the same Google service the Maps website uses.
- **The active tab.** The extension checks whether the current tab is a Google
  Maps page and talks to the content script on that page. It does not read tabs
  on any other website.

The extension has no access to your Google password, email, contacts, browsing
history or any other website.

## What the extension does with it

- Displays the lists and place names in the extension popup.
- Builds a GeoJSON file in your browser and downloads it to the location you
  choose.
- Keeps the lists and a place-name index in the memory of the current Maps tab
  and popup so searching is fast. This memory is cleared when the tab is closed
  or reloaded.

## What the extension does NOT do

- It does not send your data to the developer or to any third party.
- It does not use analytics, tracking, advertising or telemetry.
- It does not create an account or require one.
- It does not store your lists on any server.
- It does not sell or share data.
- It does not use remote code. All code is included in the extension package.

The only network requests the extension makes go to Google Maps
(`www.google.com/maps` and `www.google.co.in/maps`), using your existing Google
session. Google's handling of that data is covered by Google's own privacy
policy.

## Permissions

- **Host permission for google.com/maps and google.co.in/maps** — needed to read
  the saved-list responses the Maps page receives and to request one list's
  places for export or search.
- **Content script on the same two origins** — needed to observe those
  responses inside the page.

The extension requests no other permissions.

## Children

The extension is not directed at children and does not knowingly collect
information from anyone.

## Changes

If this policy changes, the updated version will be published at this URL with
a new date.

## Contact

Questions about this policy: <pratik.adkar@example.com>
