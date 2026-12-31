# Changelog

## 1.2.0 — 2026-12-31

- Calculate, store and display all amounts and the budget with exact decimals; the storage and backup format is unchanged.
- Editing a subscription no longer changes untouched values (amount precision, month-end billing day, hidden category).
- Deliver reminders without the exact-alarm access (approximately) and catch up a reminder missed by less than 24 hours.
- Fixed a crash when adding a category named like a reserved name, and several smaller issues.
- Labels, amounts and dates are no longer cut off with large fonts; screen readers can delete and reactivate subscriptions.
- The overview no longer animates outside widget editing; removed an unused permission.
- Split large screens into smaller parts and added tests for money, compatibility, reminders and editing.

Full notes / Vollständige Hinweise: [RELEASE_NOTES.md](RELEASE_NOTES.md).

## 1.1.0 — 2026-10-31

- Outlined the dashboard's clickable donut-category rows, highlighting the selected category in the accent color.
- Added an archive view for subscriptions, with archiving and reactivation from the edit dialog.
- Made the Active/Archived view selector easier to find using the same compact button style as the category filters.
- Use filled buttons for archive actions. Swiping an archived subscription reveals reactivation; deletion from the archive is a separate edit-dialog button with confirmation and Undo.
- Archived subscriptions retain their original fields and are excluded from active totals, charts, upcoming payments, and monthly reminders.
- Included archive status in backups and added a Status column to CSV exports; archived entries have no upcoming payment date in the CSV.
- Moved subscription loading and subscription, category, budget, and restore writes off the UI thread, retaining committed data across activity recreation.
- Publish changes only after successful writes; failed saves keep the form open and show a dismissible error dialog.
- Store exact Double budget values as decimal strings while continuing to read legacy Float settings and older backups.
- Protect backup restoration with a persisted rollback journal, recovering the original subscriptions and settings after a partial failure or interrupted restore.
- Refresh date-dependent views on resume and at least every 30 seconds, including next-payment sorting and labels.
- Added the About SubTrack dialog with developer information, installed version, and a styled GitHub project button.
- Added tests for archive/reactivation, CSV status, precise budgets, failed writes, rollback recovery, month ends, leap years, and state restoration.
- Kept the existing category-visibility behavior, supported languages, currencies, navigation, and minimum Android version.

## 1.0.1 — 2026-10-03

### Fixed

- Amount fields for new and edited subscriptions and monthly budgets now accept a decimal dot or comma in both German and English, such as `9.99` and `9,99`.
- Preserved valid language-specific thousands grouping and localized currency display. Invalid or incomplete input continues to be rejected.
- Aligned the PHX SubTrack wordmark with the wider Overview cards on expanded tablet layouts.

### Compatibility

- Existing subscriptions, budgets, settings, backup files, and saved amounts are unchanged.
- Install over the existing app to retain local data. Android 8.0 remains supported.

## 1.0

### Stable release and device support

- Promoted PHX SubTrack to its first stable release.
- Added adaptive compact, medium, and expanded layouts for phones, tablets, split-screen windows, and supported book-style foldables in one APK.
- Kept phones in portrait where Android permits it while allowing tablets and unfolded foldables to rotate.
- Kept physical-device orientation classification separate from window-width layout selection.
- Added responsive side and bottom navigation with improved alignment and state retention.

### Overview and interface

- Redesigned the Overview around the distribution donut, interactive category totals, and compact next-due information.
- Made monthly costs and available budget optional, reorderable Overview cards.
- Improved large-tablet dashboard sizing, dialog widths, keyboard reachability, long-name truncation, and larger-font behavior.
- Improved donut label measurement and centering for long values and wider currency symbols.
- Refined the PHX wordmark gradient and PHX Frost light appearance.
- Changed swipe-to-delete so subscription cards remain fully visible on the left while revealing the delete action.

### Search, currencies, and updates

- Search now matches the beginning of a subscription name or any word in it.
- Added locale-aware German and English amount input with validation for malformed grouping.
- Expanded the display currency catalog to 49 ISO currencies with currency-specific fraction digits.
- Added a one-time, local currency suggestion from the Android device region for new installations.
- Preserved existing and manually selected currencies across later region changes and retained legacy symbol compatibility.
- Improved automatic and manual update feedback, last-check timestamps, and the public release-feed fallback.

### Compatibility

- Preserved subscriptions, budgets, categories, settings, reminders, CSV export, and compatible backup files.
- Verified in-place updates from the public 0.9.7 release with retained local data.
- Retained Android 8.0 as the minimum supported version and German and English as the supported app languages.
- Flip and clamshell devices remain outside official support.

## 0.9.7 Beta

### Phone and tablet support

- Added adaptive layouts for compact, medium, and expanded window widths.
- Added portrait and landscape tablet layouts to the same APK used on phones.
- Kept phones in portrait orientation where Android permits it.
- Kept tablet rotation independent from the current app-window width, including narrow split-screen windows.
- Added bottom navigation for portrait tablets and side navigation for wider landscape layouts.

### Overview and navigation

- Split the app into four direct destinations: Overview, Subscriptions, Budget, and Settings.
- Removed visible page-by-page scrolling when selecting a distant navigation destination.
- Redesigned the overview around the distribution chart, category totals, and next-due information.
- Made monthly costs and available budget optional overview cards that can be shown, hidden, and reordered.
- Added tappable category totals that highlight the matching donut segment without leaving the overview.
- Added compact next-due presentation and safe truncation for long subscription names.
- Refined header alignment, navigation spacing, and the PHX SubTrack wordmark gradient.

### Search, themes, and updates

- Changed subscription search to match the beginning of a name or any word, so `Ne` finds Netflix without matching Home Internet.
- Refined the light appearance with the new PHX Frost palette, clearer surfaces, borders, shadows, and input fields.
- Added visible feedback after automatic and manual update checks.
- Added the last successful update-check time in Settings, shown as a time for the first 24 hours and as a date afterward.
- Added a public GitHub release-feed fallback when the anonymous API limit is unavailable.

### Compatibility and validation

- Preserved subscriptions, budgets, currencies, categories, reminders, backup files, CSV export, and updater behavior.
- Preserved the selected page, search text, category filter, useful scroll positions, open dialogs, and unsaved form input across rotation and resizing.
- Verified the app on phone and tablet emulators in portrait and landscape, with large text, long German labels, full lists, dialogs, and state restoration.
- Requires Android 8.0 or newer.

## 0.9.6 Beta

### Currencies

- Added Kenyan Shilling (KES/KSh) following user feedback.
- Added Indian Rupee (INR/₹), South African Rand (ZAR/R), Czech Koruna (CZK/Kč), South Korean Won (KRW/₩), and Brazilian Real (BRL/R$).
- Currency selection changes the display only; stored amounts are not converted.
- Added a safe Euro fallback for unknown or obsolete saved currency values.
- Extended backup and restore compatibility to the new currencies.
- Verified currency presentation throughout the dashboard, budget, subscription cards, charts, reminders, and add/edit dialogs.

### Support and interface

- Added an optional **Support SubTrack** entry under Help linking to the project's PayPal page. Contributions are voluntary and do not unlock features.
- Removed oversized launcher artwork from the Android startup screen for a cleaner launch.

### Compatibility

- Existing 0.9.5 data and backups remain compatible.
- No ads, locked features, or Pro version.

[Download 0.9.6 Beta](https://github.com/MCJocky/PHX-SubTrack-Releases/releases/tag/v0.9.6)

## 0.9.5 Beta

### Update system and onboarding

- Added a daily background check for new GitHub releases.
- Added a manual update check in Settings.
- Added an update notice with a direct link to the published APK.
- Updated the tutorial for first-time installations.
- Kept the tutorial available from Settings at any time.

### Categories

- Added category visibility controls while ensuring at least one category remains visible.
- Added custom categories with a name, color, symbol, and configurable order.
- Added editing and sorting for custom categories.
- Added safe deletion with reassignment when a custom category contains subscriptions.
- Kept hidden category data intact and restored it when the category becomes visible again.
- Migrated existing subscriptions to stable internal category IDs without losing data.

### Subscription overview

- Added partial-name search with trimmed, case-insensitive matching.
- Kept category filters and sorting active while searching.
- Added a clearer empty-search message and a conditional clear button.
- Hid the upcoming billing summary while a search is active.
- Made subscription cards more compact.
- Removed the redundant monthly average from monthly subscriptions.
- Kept monthly averages for quarterly, half-yearly, and yearly subscriptions.
- Refined the compact next-billing presentation.

### Interface

- Renamed the upcoming billing information to **Next due**.
- Made the next-due element flatter and visually distinct from interactive subscription cards.
- Applied the updated presentation consistently across supported themes and languages.

### Validation

- Verified migration from existing data and behavior on a new installation.
- Verified category visibility, editing, deletion, reassignment, language changes, and theme changes.
- Verified lists, totals, charts, search, budget calculations, and next-due information.
- Verified the full updater path from an installed 0.9.4 build to the published 0.9.5 APK.



