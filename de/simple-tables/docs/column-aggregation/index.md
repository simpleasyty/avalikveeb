---
url: https://simpleasyty.com/de/simple-tables/docs/column-aggregation/
language: de
---

SPALTEN KONFIGURIEREN

# Gruppierungsaggregation

Zeigen Sie in jeder Gruppenzeile eine Zusammenfassung an. Die einzelnen Zeilen bleiben darunter erhalten.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134742042)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Gruppenzusammenfassung hinzufügen

Wählen Sie erst die Gruppierungsspalte und dann die Spalte für die Zusammenfassung.

- 1

### Grouping aktivieren

Bearbeiten Sie das Simple Table-Makro. Aktivieren Sie unter Display die Option Grouping.

- 2

### Gruppe in der Vorschau erstellen

Klicken Sie auf das Gruppierungssymbol einer Spaltenüberschrift, zum Beispiel Region. Für eine zweite Ebene klicken Sie auf eine weitere Überschrift.

- 3

### Spalte für die Zusammenfassung wählen

Öffnen Sie Columns und wählen Sie die Spalte mit den zu messenden Werten, zum Beispiel Umsatz.

- 4

### Grouping aggregation auswählen

Wählen Sie unter Aggregations eine Funktion im Menü Grouping aggregation. Prüfen Sie die Vorschau und speichern Sie das Makro.

## Zusammenfassung wählen

Die Menüoptionen richten sich nach dem Datentyp der ausgewählten Spalte. Mit None erscheint für diese Spalte keine Gruppenzusammenfassung.

| Spaltentyp | Funktion | Anzeige pro Gruppe |
| --- | --- | --- |
| Alle Typen | Anzahl | Anzahl der Zeilen in der Gruppe. |
| Alle Typen | Unterschiedliche Werte | Anzahl verschiedener Werte in der ausgewählten Spalte. |
| Zahl | Summe | Summe aller Werte, etwa der Umsatz einer Region. |
| Zahl | Durchschnitt | Durchschnittswert der Gruppe. |
| Zahl | Minimum / Maximum | Kleinster oder größter Wert der Gruppe. |
| Enum | Werte | Jede Kategorie mit ihrer Anzahl, etwa Offen (2), Erledigt (1). |
| Enum | Häufigster Wert | Häufigste Kategorie mit ihrer Anzahl, etwa Offen (2). |

## Ergebnis ansehen

Gruppieren Sie diese Umsätze nach Region und wählen Sie für Umsatz die Summe.

Ausgangsdaten (Region / Umsatz)

Nord / 120 · Nord / 80 · Süd / 50

Gruppierte Ansicht

Nord: 120 + 80 = 200. Süd: 50.

Die Gruppenzeile Nord zeigt 200, Süd zeigt 50. Klappen Sie Nord auf, um die ursprünglichen Zeilen mit 120 und 80 zu sehen.

## Was sich in der Tabelle ändert

Jede Gruppierungsebene berechnet ihre eigene Zusammenfassung. Verschiedene Spalten können unterschiedliche Funktionen verwenden. Eine Spalte ohne Gruppierung oder Aggregation zeigt in der Gruppenzeile keinen Wert. Die ursprünglichen Zeilen und Werte bleiben beim Aufklappen verfügbar.

WEITERFÜHRENDE EMPFEHLUNGEN

## Tabelle weiter gestalten

Die Gruppierung strukturiert die Zeilen; eine Fußzeilenaggregation fasst Werte am Spaltenende zusammen.

[**Gruppierung** Machen Sie wiederkehrende Werte zu klaren, aufklappbaren Abschnitten.](https://simpleasyty.com/de/simple-tables/docs/grouping/)[**Fußzeilenaggregation** Zeigen Sie eine Gesamtzusammenfassung am Ende der Tabelle.](https://simpleasyty.com/de/simple-tables/docs/footer-aggregation/)[**Spaltendatentypen** Behalten Sie beim Sortieren und Filtern eine sinnvolle Reihenfolge der Werte.](https://simpleasyty.com/de/simple-tables/docs/data-type-column/)
