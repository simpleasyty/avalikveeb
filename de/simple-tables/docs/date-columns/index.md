---
url: https://simpleasyty.com/de/simple-tables/docs/date-columns/
language: de
---

SPALTEN KONFIGURIEREN

# Datumsspalten

Verwenden Sie den Typ Datum für Fristen, Meilensteine und andere Kalenderwerte. Die Anzeige lässt sich ändern, ohne den Quellwert zu verändern.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134217754)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Datumsspalte einrichten

Wählen Sie Datum für Fristen und Meilensteine. Das Datumsformat bestimmt nur die Anzeige; der gespeicherte Wert bleibt erhalten.

- 1

Bearbeiten Sie das Simple Table-Makro und öffnen Sie Spalten.

- 2

Wählen Sie die Spalte und unter Anzeige → Datentyp die Option Datum.

- 3

Öffnen Sie Datumsformat, wählen Sie ein Format und prüfen Sie vor dem Speichern die Vorschau.

## Anzeigeformat wählen

Verwenden Sie Confluence für eine vertraute Datumsanzeige, ISO 8601 für ein eindeutiges Zahlenformat oder Benutzerdefiniert für Ihre eigene Reihenfolge von Datum und Uhrzeit.

### Confluence

Der Standard. Zeigt das Datum in einer Confluence-typischen Pill an, zum Beispiel Aug 12, 2026.

`Aug 12, 2026`

### ISO 8601

Zeigt JJJJ-MM-TT an, zum Beispiel 2026-08-12. Geeignet für eindeutige Datumsangaben in kompakten Tabellen.

`2026-08-12`

### Benutzerdefiniert

Legen Sie die Reihenfolge von Tag, Monat, Jahr und Uhrzeit selbst fest. Sie können eines der Beispiele unten übernehmen; ein leeres Feld zeigt Jahr-Monat-Tag.

`12/08/2026`

## Beispiele für eigene Datumsformate

Wählen Sie Benutzerdefiniert und geben Sie eines dieser Muster ein. Rechts sehen Sie, wie derselbe Datumswert angezeigt wird.

dd/mm/yyyy

12/08/2026

yyyy-mm-dd

2026-08-12

dd/mm/yyyy hh:MM

12/08/2026 14:05

Die Beispiele verwenden den 12. August 2026 um 14:05 Uhr. Ein eigenes Format zeigt Datum und Uhrzeit in der Zeitzone der betrachtenden Person; ISO 8601 verwendet UTC.

## Vorschau, ungültige Werte und Tabellenverhalten

Prüfen Sie die Vorschau vor dem Speichern: Sie zeigt, wie lesbare und ungültige Datumswerte in der Tabelle erscheinen.

### Vorschau im Editor

Der Editor zeigt das gewählte Format anhand eines Beispielwerts aus der Spalte. Ohne Beispiel verwendet er das aktuelle Datum.

### Ungültige Datumswerte

Ein nicht lesbarer Datumswert erscheint als „Ungültiges Datum“. Prüfen Sie gemischte oder mehrdeutige Importwerte vor dem Speichern.

### Anzeige in der Tabelle

Gültige Daten erscheinen bei importierten und nativen Tabellen in einer Confluence-Datumspille. Das gewählte Format ändert deren Beschriftung.

### Quellwert bleibt erhalten

Das gewählte Format ändert die angezeigte Datumsbeschriftung, nicht den Quellwert.

WEITERFÜHRENDE EMPFEHLUNGEN

## Datumswerte nutzen

Kombinieren Sie Datumswerte mit Filtern, Sortierung oder berechneten Spalten.

[**Filter** Legen Sie fest, welche Zeilen in der Ansicht enthalten sind.](https://simpleasyty.com/de/simple-tables/docs/filters/)[**Sortierung** Legen Sie eine hilfreiche Reihenfolge für Zeilen und Gruppen fest.](https://simpleasyty.com/de/simple-tables/docs/sorting/)[**Berechnete Spalten** Erstellen Sie neue Werte aus Feldern und Formeln, ohne die Quelldaten zu ändern.](https://simpleasyty.com/de/simple-tables/docs/calculated-column/)
