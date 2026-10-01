# PHX SubTrack 1.0

PHX SubTrack 1.0 is the first stable release. One APK now adapts to Android phones, tablets, split-screen windows, and supported book-style foldables while preserving existing subscriptions, budgets, categories, settings, and compatible backups.

## Adaptive phone, tablet, and foldable support

- Added compact, medium, and expanded layouts selected from the available app-window width.
- Phones remain in portrait where Android permits it, while tablets and unfolded book-style foldables support portrait and landscape.
- Device classification for orientation remains independent from window-based layout selection, so a tablet in narrow split screen is not treated as a phone.
- Added side navigation for sufficiently wide windows and bottom navigation for compact and portrait-oriented layouts.
- Improved navigation alignment, large-tablet dashboard sizing, dialog widths, keyboard reachability, and state restoration during rotation and resizing.
- Preserved the current page, search text, category filter, useful scroll positions, open dialogs, and unsaved form input across supported configuration changes.

## Overview and interface

- Redesigned the Overview around the distribution donut, category totals, and next-due information.
- Category rows are interactive and filter the donut without automatically leaving the Overview.
- Monthly costs and available budget can be shown, hidden, and reordered; the default Overview remains focused on the donut and next due.
- Improved donut animation behavior, long amount fitting, centered monthly and yearly totals, and rendering with larger Android font sizes.
- Added compact next-due presentation and safe truncation for long subscription names.
- Refined the PHX wordmark gradient, navigation spacing, tablet cards, and PHX Frost light appearance.
- Swipe-to-delete now keeps the leading edge of subscription cards visible while revealing the delete action.

## Subscriptions, search, and budget

- Added four direct destinations: **Overview**, **Subscriptions**, **Budget**, and **Settings**.
- Search now matches the beginning of a subscription name or any word in it, so `Ne` finds Netflix without matching Home Internet.
- Existing category filters, sorting, billing intervals, budget calculations, reminders, CSV export, and backup behavior remain available.
- German and English amount input now follows the selected app language for decimal and thousands separators and rejects malformed grouping.

## Currency improvements

- Expanded the display currency catalog to 49 ISO currencies with currency-specific fraction digits.
- New installations suggest a supported currency from Android's configured device region and store that choice once.
- Existing or manually selected currencies are never replaced by later region changes.
- Older symbol-based settings and compatible backups remain readable.
- Region detection happens locally and requires no location permission, GPS, IP lookup, or network request.
- Currency selection changes display formatting only; saved amounts are never converted.

## Updates and compatibility

- Improved automatic and manual GitHub update feedback.
- Settings display the last successful check as a time for the first 24 hours and as a date afterward.
- Added a public GitHub release-feed fallback when the anonymous API is unavailable.
- Existing 0.9.5, 0.9.6, and 0.9.7 installations can update in place with their local data retained.
- Android 8.0 remains the minimum supported Android version.
- SubTrack remains free, contains no advertisements, and requires no account.

## Tested configurations

- Pixel 6 smartphone
- Pixel Tablet in portrait, landscape, and resizable-window configurations
- Pixel 10 Pro Fold in supported folded and unfolded configurations
- Light and dark appearances, German and English, normal and increased font sizes, long names, and multiple currency formats

Flip and clamshell devices, including cover displays and half-open tabletop modes, are not officially supported in version 1.0.

## Installation

Download **`PHX-SubTrack-v1.0.apk`** below and install it over your existing PHX SubTrack version. Android should retain all local app data. Creating a current backup from **Settings → Create backup** before updating is recommended.

**SHA-256:** `18CE0C73FBE3D4C2F9205F81CE692B3ADC9A394C8E0C3D6D0ACE9AD98BE61AA0`

See the [README](https://github.com/MCJocky/PHX-SubTrack-Releases#readme) for screenshots, feature details, installation instructions, and feedback options.
