# PHX SubTrack 1.1.0

Stable release / Stabile Version — 2026-10-31

## Deutsch

- **Donut-Kategorien:** Dezente Umrandungen machen die anklickbaren Kategoriezeilen erkennbar; die Auswahl wird in der Akzentfarbe hervorgehoben.
- **Abo-Archiv:** Abos archivieren und später reaktivieren. Preise, Kategorie und Abrechnungsdaten bleiben erhalten.
- **Archiv bedienen:** Eigene Buttons zum Archivieren und Reaktivieren. Wischen im Archiv bietet Reaktivieren; Löschen erfolgt separat im Bearbeitungsdialog mit Bestätigung und Rückgängig-Option.
- **Klare Kostenübersicht:** Archivierte Abos zählen nicht zu laufenden Kosten, Budget, Donut, nächsten Abbuchungen oder monatlichen Erinnerungen.
- **Archivansicht:** Zwischen aktiven und archivierten Abos wechseln; Suche und Sortierung bleiben verfügbar. Im Archiv sind auch Abos aus ausgeblendeten Kategorien zugänglich.
- **Deutliche Ansichtsbuttons:** Aktiv und Archiv verwenden denselben kompakten Button-Stil wie die Kategoriefilter.
- **Sicherer speichern:** Datenänderungen laufen im Hintergrund und werden erst nach erfolgreicher Speicherung übernommen. Bei Fehlern bleibt die Eingabe geöffnet.
- **Genauere Budgets:** Auch große Budgetbeträge und drei Nachkommastellen bleiben beim Speichern und Wiederherstellen erhalten. Alte Einstellungen werden weiter gelesen.
- **Robustere Wiederherstellung:** Eine lokale Sicherung schützt vor teilweise übernommenen Backups. Unterbrochene Wiederherstellungen werden beim nächsten Laden zurückgesetzt.
- **Aktuelle Termine:** Abbuchungsdaten und ihre Sortierung aktualisieren sich beim Zurückkehren in die App und bei Tageswechseln.
- **Über SubTrack:** Neuer Info-Dialog mit Entwickler MCJocky, Versionsanzeige und GitHub-Button.
- **Export:** Backups enthalten den Archivstatus; CSV erhält eine zusätzliche Status-Spalte.

## English

- Outlined the donut-category rows so they are visibly interactive, with an accent-colored outline for the selected category.
- Archive and reactivate subscriptions without losing their original details.
- Use dedicated archive and reactivate buttons. Swiping archived entries offers reactivation; deletion is a separate edit-dialog action with confirmation and Undo.
- Exclude archived subscriptions from recurring totals, budget, charts, upcoming payments, and monthly reminders.
- Switch between active and archived subscriptions, with search and sorting. Archived entries from hidden categories remain accessible.
- Find Active and Archived views through compact buttons matching the category-filter style.
- Save changes in the background and apply them only after a successful write. Failed saves preserve the open form.
- Preserve budget precision, including large values and three decimal places, while retaining compatibility with older settings and backups.
- Recover original data after a partially failed or interrupted backup restore using a local rollback journal.
- Refresh upcoming-payment dates and sorting on app resume and after day changes.
- Open the new About dialog for developer information, the installed version, and the GitHub project button.
- Retain archive status in backups and include a new Status column in CSV exports.

## Compatibility

Older backups remain readable. The backup schema number remains 2, with an optional archive field. Versions before 1.1.0 do not understand archive status and may treat archived entries as active if a new backup is restored there. New backups should therefore be restored with 1.1.0 or later.

The existing display-only currency behavior and category visibility rules remain unchanged. No account, currency conversion, new language, or online storage was added. Supported devices remain smartphones, tablets, and supported book-style foldables; flip-style foldables remain unsupported.
## Installation / Update

Download **PHX-SubTrack-v1.1.0.apk** and install it over your existing app to retain local data. Android 8.0 (API 26) or newer is required. There is no required account and the app remains free.

Lade **PHX-SubTrack-v1.1.0.apk** herunter und installiere sie über der vorhandenen App, um lokale Daten zu behalten. Android 8.0 (API 26) oder neuer ist erforderlich. Die App bleibt kostenlos und ohne erforderliches Konto.

Backups containing archived entries should be restored with 1.1.0 or newer. Older app versions may treat archived entries as active.

Backups mit archivierten Einträgen mit 1.1.0 oder neuer wiederherstellen. Ältere App-Versionen können archivierte Einträge als aktiv behandeln.

## APK

- Package: `com.phx.subtrack`
- Version: **1.1.0** · versionCode **19**
- Size / Größe: **10,718,760 bytes** (10.72 MB / 10.22 MiB)
- Same signing certificate as public 1.0.1 / Identisches Signaturzertifikat wie die öffentliche 1.0.1.

## SHA-256

```text
DE8018303CE8EFDAD32DB7260431236071164E52B8A8D195A98A835EDAC5FD28  PHX-SubTrack-v1.1.0.apk
```
