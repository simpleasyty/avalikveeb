---
url: https://simpleasyty.com/de/guides/import-excel-into-confluence/
language: de
---

Simple Tables

# Excel in Confluence importieren

Simple Tables liest XLS- und XLSX-Dateien im Browser und erstellt daraus eine konfigurierbare Tabelle auf der Confluence-Seite.

Einsteigen  15 Min. zum Ausprobieren

## Ihr Ergebnis

Ein Excel-Blatt mit vier Datensätzen als interaktive Tabelle und eine wiederholbare Prüfung vor jeder Aktualisierung.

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

## Arbeitsmappe vorbereiten

Verwenden Sie eine eindeutige Kopfzeile, konsistente Spalten und keine dekorativen Zeilen innerhalb des Datensatzes.

2

## Datei importieren

Fügen Sie das Simple-Table-Makro ein, wählen oder laden Sie die Arbeitsmappe hoch, wählen Sie das Blatt und prüfen Sie die Vorschau.

- 1Simple Table einfügen

- 2XLS/XLSX auswählen

- 3Überschriften und Typen prüfen

- 4Steuerungen konfigurieren

- 5Seite veröffentlichen

3

## Vor dem Veröffentlichen prüfen

Prüfen Sie Daten, Nullwerte, leere Zellen und Sortierung in der Vorschau.

## Ergebnis überprüfen

- Erstellen Sie ein Blatt aus dem Beispiel, speichern Sie es als XLSX und prüfen Sie nach dem Import vier Zeilen.

- Hours ergibt 16; Delta bleibt die Zahl 0 und Due lässt sich als Datum sortieren.

- Prüfen Sie das gewählte Arbeitsblatt. Importieren Sie eine geänderte Datei erneut und kontrollieren Sie die Anzahl.

## Wenn etwas nicht wie erwartet aussieht

### Zusätzliche Titel- oder Summenzeilen erscheinen

Verwenden Sie einen rechteckigen Datensatz mit einer Kopfzeile. Entfernen Sie dekorative Zeilen und vorberechnete Summen.

### Die Tabelle folgt Excel-Änderungen nicht

Eine hochgeladene Datei ist ein importierter Stand. Ersetzen oder importieren Sie die Quelle bewusst erneut; es gibt dadurch keine automatische Excel-Synchronisierung.

## In der Dokumentation weiterlesen

- [Importdokumentation](https://simpleasyty.com/de/simple-tables/docs/file-upload/)

- [Spaltendatentypen](https://simpleasyty.com/de/simple-tables/docs/data-type-column/)

- [Berechnete Spalten](https://simpleasyty.com/de/simple-tables/docs/calculated-column/)

## Fragen zu diesem Workflow

**Werden XLS und XLSX unterstützt?** 

Ja. Beide Formate sind als Excel-Quellen dokumentiert.

**Wird die Arbeitsmappe an einen externen Konvertierungsdienst gesendet?** 

Der dokumentierte Workflow liest die Datei clientseitig in der Forge-App ein und verwendet keinen externen Dateikonvertierungsdienst.
