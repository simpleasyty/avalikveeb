---
url: https://simpleasyty.com/de/guides/calculate-totals-in-confluence-table/
language: de
---

Simple Tables

# Summen in einer Confluence-Tabelle berechnen

Simple Tables berechnet Zusammenfassungen in der Tabellenfußzeile oder pro Gruppe, je nachdem ob Sie ein Gesamtergebnis oder Werte je Kategorie benötigen.

Workflow aufbauen  15 Min. zum Ausprobieren

## Ihr Ergebnis

Eine geprüfte Stundensumme und Teamsummen, mit klarer Trennung von Zeilenformeln und Aggregationen.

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

## Aggregation wählen

Verwenden Sie Summe für additive Werte, Durchschnitt für Mittelwerte, Anzahl für Datensätze sowie Minimum oder Maximum für Grenzen.

2

## Fußzeilensummen konfigurieren

Bearbeiten Sie die Tabelle, öffnen Sie die Spaltenaggregation, wählen Sie Zahlenspalte und Aggregation und aktivieren Sie die Fußzeile.

- 1Spaltentyp setzen

- 2Fußzeilenaggregation wählen

- 3Darstellung auswählen

- 4Leere und Nullwerte testen

3

## Nach Gruppe berechnen

Gruppieren Sie beispielsweise nach Team oder Region und wenden Sie die Aggregation auf die Wertespalte an.

## Ergebnis überprüfen

- Setzen Sie Hours auf Zahl und die Fußzeilenaggregation auf SUM: Das Ergebnis ist 16.

- Vergleichen Sie AVG = 4 und COUNT = 4 und ihre unterschiedliche Bedeutung.

- Gruppieren Sie nach Team: Platform ergibt 13 und Support 3 Stunden.

## Wenn etwas nicht wie erwartet aussieht

### Eine vorhandene Summenzeile wird mitgerechnet

Entfernen Sie vorberechnete Summen aus der Quelle. Eine Aufgabe entspricht einer Zeile; Fußzeile oder Gruppe berechnet die Summe.

### Leerwerte und null sehen gleich aus

Prüfen Sie die Quelle. Deltas 0 Stunden ist ein echter Zahlenwert; ein leeres Feld bedeutet, dass kein Wert geliefert wurde.

## In der Dokumentation weiterlesen

- [Fußzeilenaggregation](https://simpleasyty.com/de/simple-tables/docs/footer-aggregation/)

- [Gruppierungsaggregation](https://simpleasyty.com/de/simple-tables/docs/column-aggregation/)

- [Zahlenspalten](https://simpleasyty.com/de/simple-tables/docs/data-type-column/)

## Fragen zu diesem Workflow

**Warum wird keine Summe berechnet?** 

Die Spalte könnte Text verwenden oder Werte enthalten, die nicht als Zahlen interpretiert werden können.

**Kann Simple Tables einen Durchschnitt berechnen?** 

Ja. Durchschnittswerte werden in den dokumentierten Aggregations- und Ausdrucksfunktionen unterstützt.
