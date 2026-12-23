---
url: https://simpleasyty.com/de/guides/import-csv-into-confluence/
language: de
---

Simple Tables

# CSV in Confluence importieren

CSV eignet sich, wenn ein anderes System Zeilen und Spalten exportieren kann, aber keine Live-Verbindung zu Confluence benötigt wird.

Einsteigen  10 Min. zum Ausprobieren

## Ihr Ergebnis

Eine sauber importierte Aufgabentabelle mit vorhersehbaren Datentypen und einem klaren Ablauf zum Ersetzen der Quelle.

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

## CSV prüfen

Prüfen Sie Trennzeichen, Kopfzeile, Kodierung und Anführungszeichen. Konsistente Werte helfen bei der Typenerkennung.

2

## Tabelle erstellen

Fügen Sie Simple Table ein, fügen Sie CSV ein oder wählen Sie die Datei, prüfen Sie die Vorschau und veröffentlichen Sie.

- 1CSV einfügen oder auswählen

- 2Überschriften prüfen

- 3Zahlen und Daten bestätigen

- 4Benötigte Steuerungen aktivieren

- 5Veröffentlichen

3

## Daten aktualisieren

Bearbeiten Sie bei Änderungen das Makro und ersetzen oder aktualisieren Sie die importierten Daten. Prüfen Sie danach Berechnungen und Gruppierung.

## Ergebnis überprüfen

- Das Beispiel muss fünf Spalten und vier Datenzeilen ergeben.

- Hours ist eine Zahl, Due ein Datum und Aufgaben sind Text. Hours ergibt insgesamt 16.

- Prüfen Sie nach dem CSV-Austausch Spaltenzuordnung, Berechnungen und gespeicherte Bedingungen.

## Wenn etwas nicht wie erwartet aussieht

### Ein Wert erzeugt eine zusätzliche Spalte

Prüfen Sie Trennzeichen und Anführungszeichen in der Quelle. Testen Sie auch Werte mit Kommas und Zeilenumbrüchen.

### Eine Kennung verliert führende Nullen

Belassen Sie Kennungen als Text. Ein Zahlentyp passt zu Mengen, nicht zu jeder Ziffernfolge.

## In der Dokumentation weiterlesen

- [CSV oder JSON einfügen](https://simpleasyty.com/de/simple-tables/docs/paste/)

- [Dateien hochladen](https://simpleasyty.com/de/simple-tables/docs/file-upload/)

- [Suche](https://simpleasyty.com/de/simple-tables/docs/search-bar/)

## Fragen zu diesem Workflow

**Kann ich CSV direkt einfügen?** 

Ja. Simple Tables unterstützt eingefügte CSV- und JSON-Inhalte.

**Was geschieht mit gemischten Zahlen- und Textwerten?** 

Die Erkennung verwendet die vorhandenen Werte. Prüfen Sie gemischte Spalten in der Vorschau und setzen Sie bei Bedarf den passenden Typ ausdrücklich.
