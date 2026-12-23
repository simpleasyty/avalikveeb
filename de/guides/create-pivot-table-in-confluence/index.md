---
url: https://simpleasyty.com/de/guides/create-pivot-table-in-confluence/
language: de
---

Simple Tables

# Eine Pivot-Tabelle in Confluence erstellen

Eine Pivot-Tabelle fasst wiederholte Datensätze nach einer oder mehreren Kategorien zusammen. Beginnen Sie mit klaren, zeilenbasierten Daten.

Vertiefen  20 Min. zum Ausprobieren

## Ihr Ergebnis

Eine Team-×-Status-Auswertung, deren Summen den ursprünglichen 16 Stunden entsprechen.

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

## Quelle vorbereiten

Verwenden Sie einen Datensatz pro Zeile, getrennte Kategoriespalten und numerische Messwerte.

2

## Pivot konfigurieren

Öffnen Sie die Pivot-Konfiguration, wählen Sie Zeilendimensionen, Wertespalte und Aggregation und prüfen Sie die Zusammenfassung.

- 1Kategorische Felder wählen

- 2Numerischen Wert wählen

- 3Aggregation auswählen

- 4Summen und leere Kategorien prüfen

3

## Lesbare Zusammenfassung veröffentlichen

Verwenden Sie kurze Bezeichnungen und nicht zu viele Dimensionen. Verlinken Sie bei Bedarf auf die zugrunde liegende gruppierte Tabelle.

## Ergebnis überprüfen

- Wählen Sie Team für Zeilen, Status für Spalten, Hours als Wert und SUM als Aggregation.

- Platform: Open 8, Done 5. Support: Open 3, Done 0. Gesamtsumme: 16.

- COUNT beantwortet eine andere Frage: Jedes Team hat zwei Aufgaben. Wechseln Sie für den Stundenbericht zurück zu SUM.

## Wenn etwas nicht wie erwartet aussieht

### Die Auswertung zählt Aufgaben statt Stunden

Prüfen Sie Wertefeld und Aggregation. COUNT zählt Datensätze; SUM benötigt die numerische Spalte Hours.

### Die Summen sind zu groß

Prüfen Sie doppelte Datensätze und Zwischensummenzeilen in der Quelle. Ein Pivot verarbeitet alle gelieferten Zeilen.

## In der Dokumentation weiterlesen

- [Pivot-Tabellen](https://simpleasyty.com/de/simple-tables/docs/pivot-tables/)

- [Gruppierungsaggregationen](https://simpleasyty.com/de/simple-tables/docs/column-aggregation/)

## Fragen zu diesem Workflow

**Welche Datenform eignet sich für Pivot?** 

Flache Datensätze mit einer Zeile pro Ereignis oder Objekt und getrennten Kategorie- und Zahlenspalten.

**Kann ich Zeilen statt Zahlen summieren?** 

Ja. COUNT ist eine der dokumentierten Aggregationsmöglichkeiten.
