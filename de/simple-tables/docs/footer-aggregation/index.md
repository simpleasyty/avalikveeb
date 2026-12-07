---
url: https://simpleasyty.com/de/simple-tables/docs/footer-aggregation/
language: de
---

SPALTEN KONFIGURIEREN

# Fußzeilenaggregation

Zusammenfassungen am Ende der Tabelle anzeigen.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134676506)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Eine Fußzeilenzusammenfassung hinzufügen

Wählen Sie die Spalte und die Berechnung, die am unteren Rand der Tabelle erscheinen soll.

- 1

### Spalten öffnen

Bearbeiten Sie das Makro und wechseln Sie zum Tab Spalten.

- 2

### Messspalte erweitern

Klicken Sie auf die Spalte, für die Sie eine Summe, Anzahl oder andere Zusammenfassung anzeigen möchten.

- 3

### Fußzeilenaggregation auswählen

Wählen Sie in Aggregations im Menü Footer aggregation eine Funktion. Die Vorschau fügt das Ergebnis direkt unter der Tabelle hinzu; speichern oder veröffentlichen Sie anschließend die Seite.

## Zusammenfassung wählen

Die Auswahl richtet sich nach dem Datentyp der Spalte.

| Spaltentyp | Funktion | Ergebnis in der Fußzeile |
| --- | --- | --- |
| Alle Typen | Count | Anzahl der Zeilen im aktuellen Ergebnis. |
| Alle Typen | Count distinct | Anzahl unterschiedlicher, nicht leerer Werte. |
| Number | Sum / Average | Summe oder Durchschnitt der Zahlen. |
| Number | Min / Max | Kleinster oder größter Zahlenwert. |
| Enum | Values / Mode | Anzahl je Kategorie oder häufigster Wert. |

## Beispiel: Umsatzsumme

Stellen Sie für Umsatz die Funktion Sum ein. Die ursprünglichen Zeilen bleiben erhalten.

Umsatzwerte

120 · 80 · 50

Summe in der Fußzeile

250

## So verhält sich die Fußzeile

Die Zusammenfassung ändert die Anzeige, nicht die Quelldaten.

### Aktuelles Ergebnis

Die Fußzeile wird für die Zeilen neu berechnet, die nach Filtern und Suche im aktuellen Ergebnis enthalten sind.

### Eine Funktion je Spalte

Jede Spalte kann ihre eigene Fußzeilenfunktion haben, zum Beispiel Sum für Umsatz und Count für Bestellungen.

### Ursprüngliche Werte

Die Berechnung ergänzt nur einen Wert in der Fußzeile; die Datenzeilen bleiben unverändert.

WEITERFÜHRENDE EMPFEHLUNGEN

## Passende Einstellungen kombinieren

Zusammenfassungen am Ende der Tabelle anzeigen.

[**Spaltenaggregationen** Zeigen Sie Summen, Anzahlen und andere Zusammenfassungen für gruppierte Daten.](https://simpleasyty.com/de/simple-tables/docs/column-aggregation/)[**Filter** Legen Sie fest, welche Zeilen in der Ansicht enthalten sind.](https://simpleasyty.com/de/simple-tables/docs/filters/)[**Spaltendatentypen** Behalten Sie beim Sortieren und Filtern eine sinnvolle Reihenfolge der Werte.](https://simpleasyty.com/de/simple-tables/docs/data-type-column/)
