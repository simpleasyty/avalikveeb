---
url: https://simpleasyty.com/de/guides/group-rows-in-confluence-table/
language: de
---

Simple Tables

# Zeilen in einer Confluence-Tabelle gruppieren

Gruppierung macht wiederholte Kategorien zu übersichtlichen Abschnitten. Sie eignet sich für Statusberichte, Verantwortlichkeiten und operative Warteschlangen.

Workflow aufbauen  15 Min. zum Ausprobieren

## Ihr Ergebnis

Eine nach Teams organisierte Aufgabenliste mit Gruppensummen und zugänglichen Detaildaten.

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

## Sinnvolle Gruppe wählen

Wählen Sie eine Spalte mit einer überschaubaren Zahl wiederkehrender Werte, etwa Status, Team, Region oder Quartal.

2

## Gruppierung konfigurieren

Aktivieren Sie Gruppierung, wählen Sie die erste Spalte, fügen Sie eine weitere Ebene nur bei besserer Verständlichkeit hinzu und wählen Sie bei Bedarf Aggregationen.

- 1Kategoriespalte wählen

- 2Gruppenebenen ordnen

- 3Auf- oder zugeklapptes Verhalten festlegen

- 4Bei Bedarf Summen ergänzen

3

## Ergebnis lesbar halten

Zu viele Ebenen verbergen Datensätze. Bevorzugen Sie eine oder zwei Dimensionen und verwenden Sie Sortierung innerhalb der Gruppen.

## Ergebnis überprüfen

- Gruppieren Sie nach Team: Platform und Support enthalten je zwei Datensätze.

- Fügen Sie Status nur bei Bedarf als zweite Ebene hinzu. Alpha liegt unter Platform → Open.

- Hours mit SUM ergibt 13 + 3 = 16. Testen Sie Aufklappen und Seitennavigation.

## Wenn etwas nicht wie erwartet aussieht

### Fast jede Zeile bildet eine eigene Gruppe

Wählen Sie eine wiederkehrende Kategorie wie Team statt eines eindeutigen Aufgabennamens. Entfernen Sie unnötige Ebenen.

### Die Seitennavigation scheint Zeilen auszulassen

Bei Gruppierung zählt die Seitengröße oberste Gruppen. Klappen Sie diese auf, um die enthaltenen Datensätze zu sehen.

## In der Dokumentation weiterlesen

- [Gruppierung](https://simpleasyty.com/de/simple-tables/docs/grouping/)

- [Gruppierungsaggregationen](https://simpleasyty.com/de/simple-tables/docs/column-aggregation/)

## Fragen zu diesem Workflow

**Kann ich nach mehreren Spalten gruppieren?** 

Ja. Simple Tables unterstützt mehrere Gruppierungsebenen.

**Welche Spalten eignen sich schlecht?** 

Überwiegend eindeutige Werte und langer Freitext erzeugen meist zu viele Gruppen.
