---
url: https://simpleasyty.com/de/guides/sort-table-in-confluence/
language: de
---

Simple Tables

# Eine Tabelle in Confluence sortieren

Confluence kann Zeilen einer nativen Tabelle für Leser sortieren. Simple Tables macht die Sortierung Teil einer wiederverwendbaren Tabellenkonfiguration.

Einsteigen  10 Min. zum Ausprobieren

## Ihr Ergebnis

Eine Aufgabentabelle, die Leser nach Aufwand oder Fälligkeit sortieren können, mit korrekt erkannten Zahlen und Datumswerten.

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

## Eine native Tabelle sortieren

Veröffentlichen Sie die Seite, wählen Sie die Sortierung in einer Kopfzelle und ändern Sie damit die sichtbare Reihenfolge.

- 1Kopfzeile verwenden

- 2Passende Spalte wählen

- 3Erneut wählen, um Richtung oder Reihenfolge zu ändern

2

## Mit Simple Tables sortieren

Öffnen Sie die Einrichtung, prüfen Sie die Datentypen und veröffentlichen Sie das Makro. Sortieren Sie anschließend über die Tabellenköpfe.

3

## Ergebnis prüfen

Testen Sie leere Werte, Zahlen, Daten und gemischten Text. Prüfen Sie bei unerwarteter Reihenfolge zuerst den Datentyp.

## Ergebnis überprüfen

- Hours aufsteigend: Delta, Gamma, Beta, Alpha (0, 3, 5, 8).

- Due aufsteigend: Alpha, Gamma, Beta, Delta. Die gesamte Zeile muss zusammenbleiben.

- Laden Sie die veröffentlichte Seite neu und unterscheiden Sie gespeicherte Einstellungen von temporären Leseraktionen.

## Wenn etwas nicht wie erwartet aussieht

### 8 steht vor 30

Prüfen Sie Zahlentyp und Originalwerte. Kennungen bleiben Text; entfernen Sie Einheiten nur bei echten Mengenwerten.

### Das Sortiersymbol fehlt

Aktivieren Sie Sorting unter Display. Prüfen Sie eine normale Spaltenüberschrift statt einer übergeordneten Pivot-Überschrift.

## In der Dokumentation weiterlesen

- [Sortierung](https://simpleasyty.com/de/simple-tables/docs/sorting/)

- [Spaltendatentypen](https://simpleasyty.com/de/simple-tables/docs/data-type-column/)

## Fragen zu diesem Workflow

**Kann Confluence ohne App sortieren?** 

Ja. Native Confluence-Tabellen bieten eine Sortierung über Überschriften auf veröffentlichten Seiten.

**Warum werden Zahlen manchmal falsch sortiert?** 

Als Text behandelte Werte werden lexikografisch sortiert. Wählen Sie einen Zahlentyp, wenn numerische Reihenfolge benötigt wird.

## Quellen

- [Atlassian-Anleitung zu nativen Tabellen](https://www.atlassian.com/software/confluence/resources/guides/best-practices/make-tables)
