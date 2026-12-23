---
url: https://simpleasyty.com/de/guides/export-confluence-table-to-excel/
language: de
---

Simple Tables

# Eine Confluence-Tabelle nach Excel exportieren

Simple Tables kann Download-Steuerungen anzeigen, damit Leser dargestellte Tabellendaten in CSV- oder Excel-Workflows übernehmen können.

Workflow aufbauen  10 Min. zum Ausprobieren

## Ihr Ergebnis

Ein XLSX- oder CSV-Export mit geprüftem Zeilen- und Spaltenumfang gegenüber der veröffentlichten Tabelle.

## Bevor Sie beginnen

- Simple Tables ist auf der Confluence-Site installiert; Sie dürfen die Beispielseite bearbeiten.

- Ein kleiner repräsentativer Datensatz. Behalten Sie die Überschriften Task, Team, Status, Hours und Due im gesamten Beispiel bei.

## Praxisbeispiel

Vier Aufgaben zum Nachvollziehen des Ergebnisses

```
Task,Team,Status,Hours,Due
Alpha,Platform,Open,8,2027-01-15
Beta,Platform,Done,5,2027-02-01
Gamma,Support,Open,3,2027-01-20
Delta,Support,Done,0,2027-02-05
```

1

## Downloads aktivieren

Bearbeiten Sie die Tabelle, öffnen Sie die Anzeigeeinstellungen, aktivieren Sie den Download und veröffentlichen Sie die Seite.

- 1Tabelleneinstellungen öffnen

- 2Download aktivieren

- 3Veröffentlichen

- 4Als Seitenleser testen

2

## Exportierte Werte prüfen

Prüfen Sie berechnete Spalten, formatierte Zahlen, ausgeblendete Spalten und gefilterte Zeilen mit einem repräsentativen Beispiel.

3

## CSV oder Excel wählen

CSV ist portabel und leicht automatisierbar. Excel passt zu Teams, die in einer Tabellenkalkulation weiterarbeiten möchten.

## Ergebnis überprüfen

- Aktivieren Sie Downloads und filtern Sie Status auf Open. Die XLSX-Datei enthält Alpha und Gamma.

- Blenden Sie Due aus und prüfen Sie, dass diese Spalte im Export der sichtbaren Spalten fehlt.

- Vergleichen Sie Werte, Überschriften und Zeilenanzahl. Exportiert werden Werte, nicht Formeln und Gestaltung der ursprünglichen Arbeitsmappe.

## Wenn etwas nicht wie erwartet aussieht

### Nur ein Teil der Datensätze wird exportiert

Entfernen Sie aktive Filter für die vollständige aufgelöste Tabelle. Downloads verwenden gefilterte Zeilen über alle Ergebnisseiten.

### CSV öffnet sich mit unerwarteten Spalten

Prüfen Sie die Trennzeichenerkennung und Werte mit Kommas oder Zeilenumbrüchen. Verwenden Sie bei Bedarf XLSX.

## In der Dokumentation weiterlesen

- [CSV oder Excel herunterladen](https://simpleasyty.com/de/simple-tables/docs/download-csv-excel/)

- [Berechnete Spalten](https://simpleasyty.com/de/simple-tables/docs/calculated-column/)

## Fragen zu diesem Workflow

**Können Seitenleser Daten herunterladen?** 

Ja, wenn die Downloadfunktion in der Tabellenkonfiguration aktiviert ist.

**Enthält der Export berechnete Spalten?** 

Berechnete Spalten liefern Tabellenwerte und werden entsprechend dem dokumentierten Exportumfang berücksichtigt. Prüfen Sie den konkreten Ablauf mit repräsentativen Daten.
