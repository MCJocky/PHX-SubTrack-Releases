# PHX SubTrack

A free, local subscription tracker for Android phones, tablets, and supported book-style foldables. Track recurring costs, budgets, and upcoming payments without an account.

Ein kostenloser, lokaler Abo-Tracker für Android-Smartphones, Tablets und unterstützte Book-Foldables. Behalte laufende Kosten, Budgets und nächste Abbuchungen ohne Benutzerkonto im Blick.

![Version 1.2.0](https://img.shields.io/badge/version-1.2.0-ec2b7a)
![Stable](https://img.shields.io/badge/status-stable-22c55e)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3ddc84)

## Download / Herunterladen

**[Download PHX-SubTrack-v1.2.0.apk](https://github.com/MCJocky/PHX-SubTrack-Releases/releases/download/v1.2.0/PHX-SubTrack-v1.2.0.apk)** · **[Release 1.2.0](https://github.com/MCJocky/PHX-SubTrack-Releases/releases/tag/v1.2.0)**

Android **8.0 (API 26)** or newer. One APK for all supported device types. Install over the existing app to retain your local data; do not uninstall first. If Android asks, allow your browser or file manager to install apps from this source.

Android **8.0 (API 26)** oder neuer. Eine APK für alle unterstützten Gerätetypen. Installiere das Update über die vorhandene App, um lokale Daten zu behalten; deinstalliere sie vorher nicht. Erlaube bei Bedarf deinem Browser oder Dateimanager die Installation aus dieser Quelle.

Checksums / Prüfsummen: [SHA256SUMS.txt](SHA256SUMS.txt)

## What's new in 1.2.0

- **Exact amounts:** amounts and budget are calculated and stored with exact decimals.
- **Editing is safe:** saving a subscription no longer rounds amounts, moves a billing day at month end or switches a hidden category.
- **More reliable reminders:** they arrive even without the “Alarms & reminders” access (then around the chosen time) and are caught up after a restart.
- **Crash fixed** when adding a category named like “contract”.
- **Large fonts and accessibility:** labels, amounts and dates are no longer cut off; delete and reactivate with a screen reader.
- **Battery:** the overview only animates while you edit it.

Full bilingual notes: [RELEASE_NOTES.md](RELEASE_NOTES.md). Previous releases: [CHANGELOG.md](CHANGELOG.md).

## Neu in 1.2.0

- **Exakte Beträge:** Beträge und Budget werden mit exakten Dezimalzahlen berechnet und gespeichert.
- **Sicher bearbeiten:** Beim Speichern werden keine Beträge mehr gerundet, Abbuchungstage am Monatsende verschoben oder ausgeblendete Kategorien gewechselt.
- **Verlässlichere Erinnerungen:** Sie kommen auch ohne die Freigabe „Alarme & Erinnerungen“ (dann ungefähr zur eingestellten Zeit) und werden nach einem Neustart nachgeholt.
- **Absturz behoben** beim Anlegen einer Kategorie mit Namen wie „contract“.
- **Große Schrift und Bedienungshilfen:** Beschriftungen, Beträge und Datum werden nicht mehr abgeschnitten; Löschen und Reaktivieren auch mit Screenreader.
- **Akku:** Die Übersicht animiert nur noch im Bearbeitungsmodus.

Vollständige zweisprachige Hinweise: [RELEASE_NOTES.md](RELEASE_NOTES.md). Versionsverlauf: [CHANGELOG.md](CHANGELOG.md).

## Screenshots

Current 1.1.0 screenshots use English, USD, and synthetic example data. / Aktuelle 1.1.0-Aufnahmen mit englischer Oberfläche, USD und ausschließlich Beispieldaten.

### Smartphone · Pixel 6

<table>
  <tr>
    <td align="center"><strong>Overview / Übersicht</strong><br><a href="screenshots/1.1.0/smartphone/overview.png"><img src="screenshots/1.1.0/smartphone/overview.png" width="230" alt="1.1.0 smartphone overview with subtle interactive category outlines"></a></td>
    <td align="center"><strong>Subscriptions / Abos</strong><br><a href="screenshots/1.1.0/smartphone/subscriptions.png"><img src="screenshots/1.1.0/smartphone/subscriptions.png" width="230" alt="Active subscriptions with category-style archive view buttons"></a></td>
    <td align="center"><strong>Archive / Archiv</strong><br><a href="screenshots/1.1.0/smartphone/archive.png"><img src="screenshots/1.1.0/smartphone/archive.png" width="230" alt="Archived subscriptions in PHX SubTrack 1.1.0"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Budget</strong><br><a href="screenshots/1.1.0/smartphone/budget.png"><img src="screenshots/1.1.0/smartphone/budget.png" width="230" alt="Monthly budget and category breakdown with sample data"></a></td>
    <td align="center"><strong>Settings / Einstellungen</strong><br><a href="screenshots/1.1.0/smartphone/settings.png"><img src="screenshots/1.1.0/smartphone/settings.png" width="230" alt="PHX SubTrack settings"></a></td>
    <td align="center"><strong>About / Über SubTrack</strong><br><a href="screenshots/1.1.0/smartphone/about.png"><img src="screenshots/1.1.0/smartphone/about.png" width="230" alt="About dialog with MCJocky, version 1.1.0, and GitHub button"></a></td>
  </tr>
</table>

### Tablet · Pixel Tablet

<table>
  <tr>
    <td align="center"><strong>Overview / Übersicht</strong><br><a href="screenshots/1.1.0/tablet/overview-landscape.png"><img src="screenshots/1.1.0/tablet/overview-landscape.png" width="460" alt="Tablet landscape overview with donut and outlined category rows"></a></td>
    <td align="center"><strong>Archive / Archiv</strong><br><a href="screenshots/1.1.0/tablet/archive-landscape.png"><img src="screenshots/1.1.0/tablet/archive-landscape.png" width="460" alt="Tablet archive view with side navigation"></a></td>
  </tr>
</table>

### Foldable · Pixel 10 Pro Fold

<a href="screenshots/1.1.0/fold/overview-open.png"><img src="screenshots/1.1.0/fold/overview-open.png" width="440" alt="PHX SubTrack 1.1.0 on the unfolded Pixel 10 Pro Fold"></a>

Historical screenshots remain in [screenshots/1.0](screenshots/1.0) and [screenshots/0.9.7](screenshots/0.9.7). / Frühere Aufnahmen bleiben in diesen Ordnern erhalten.

## Features / Funktionen

- Four pages: Overview, Subscriptions, Budget, Settings / Vier Seiten: Übersicht, Abos, Budget, Einstellungen.
- Adaptive phone, tablet, and supported foldable layouts, including resizable app windows / Adaptive Ansichten auch bei Größenänderungen des App-Fensters.
- Monthly, quarterly, half-yearly, and yearly billing / Monatliche, vierteljährliche, halbjährliche und jährliche Abrechnung.
- Search, custom categories, filters, category colors and visibility / Suche, eigene Kategorien, Filter, Farben und Sichtbarkeit.
- Optional, reorderable monthly-cost and available-budget cards / Optionale, verschiebbare Monatskosten- und Budgetkarten.
- German and English, multiple themes, accent colors, and app icons / Deutsch und Englisch, verschiedene Designs, Akzentfarben und App-Icons.
- Local region-based currency suggestion for new users; display currencies do not convert stored amounts / Lokaler Währungsvorschlag nach Geräteregion bei neuen Nutzern; keine Umrechnung gespeicherter Beträge.
- Optional reminders, daily GitHub update checks, JSON backup/restore, and CSV export / Optionale Erinnerungen, tägliche GitHub-Updateprüfung, JSON-Backup und CSV-Export.
- Free, no required account, no ads or paid feature unlocks / Kostenlos, ohne erforderliches Konto, Werbung oder kostenpflichtige Freischaltungen.

## Data and backup compatibility / Daten und Backup-Kompatibilität

Data stays on your device. Export a backup through Settings before changing devices or reinstalling. Older compatible backups remain readable. The existing backup schema stays at version 2 with an optional archive field. **Restore backups containing archived subscriptions with version 1.1.0 or newer:** older app versions do not understand archive status and may treat those entries as active.

Deine Daten bleiben auf deinem Gerät. Erstelle vor einem Gerätewechsel oder einer Neuinstallation ein Backup in den Einstellungen. Ältere kompatible Backups bleiben lesbar. Das Backup-Schema bleibt bei Version 2 mit einem optionalen Archivfeld. **Backups mit archivierten Abos mit Version 1.1.0 oder neuer wiederherstellen:** Ältere App-Versionen verstehen den Archivstatus nicht und können solche Einträge als aktiv behandeln.

Currency suggestions use Android's configured region locally, without GPS, location permission, or IP-based location. / Währungsvorschläge verwenden lokal die Android-Geräteregion, ohne GPS, Standortberechtigung oder IP-Ortung.

## Device support / Geräteunterstützung

Phones remain in portrait where Android permits it. Tablets and supported book-style foldables support adaptive portrait and landscape layouts. Android's window-management rules can override orientation requests. **Flip/clamshell foldables, their cover displays, and half-open tabletop modes are not officially supported.**

Smartphones bleiben im Hochformat, soweit Android dies zulässt. Tablets und unterstützte Book-Foldables bieten adaptive Hoch- und Querformatansichten. Android kann Ausrichtungswünsche durch seine Fensterverwaltung übersteuern. **Flip-/Clamshell-Foldables, deren Außendisplays und halb geöffnete Tischmodi werden nicht offiziell unterstützt.**

## Feedback

Use **Settings → Bug Report** or [open a GitHub issue](https://github.com/MCJocky/PHX-SubTrack-Releases/issues). / Nutze **Einstellungen → Bug Report** oder [erstelle ein GitHub-Issue](https://github.com/MCJocky/PHX-SubTrack-Releases/issues).

Developer / Entwickler: **MCJocky**.
