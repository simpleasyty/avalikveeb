---
url: https://simpleasyty.com/de/simple-tables/docs/calculated-column/
language: de
---

SPALTEN KONFIGURIEREN

# Berechnete Spalten

Erstellen Sie eine Berechnung mit Ihren eigenen Spalten, prüfen Sie einige Ergebnisse und fügen Sie sie zur Tabelle hinzu. Zum Einstieg sind keine Formelkenntnisse nötig.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133333020)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Berechnung erstellen

Fügen Sie zuerst alle benötigten Quellspalten hinzu.

- 1

### Berechnete Spalten öffnen

Bearbeiten Sie das Makro. Wählen Sie in Columns erst Add column und dann Calculated columns.

- 2

### Berechnung erstellen

Wählen Sie With help oder Advanced. Prüfen Sie das Ergebnis der ersten Zeile und die Entwurfsspalte in der Tabellenvorschau.

- 3

### Hinzufügen und speichern

Geben Sie eine Spaltenüberschrift ein. Prüfen Sie den erkannten Datentyp, wählen Sie Add calculation und speichern Sie das Makro.

## Zwei Wege zum Ergebnis

Beide Wege erzeugen dieselbe berechnete Spalte.

### With help

Wählen Sie Spalten, Zahlen, Funktionen oder Bedingungen. Kombinieren Sie Werte mit +, −, ×, ÷ oder Textverkettung. Der Editor zeigt passende Optionen.

### Advanced

Geben Sie die Formel direkt ein. Das erste = wird ergänzt; Spalten und Funktionen erscheinen als Vorschläge. Ausgewählte Spaltenbezüge bleiben bei einer Umbenennung erhalten.

## Beispiel: Zeilensumme

Menge 2 mal Stückpreis 2.499 ergibt 4.998.

Ausgangswerte

Menge = 2 · Stückpreis = 2.499

Berechnung

Menge × Stückpreis

Ergebnis

4.998

## Vorschau und Prüfung

Der Entwurf lässt sich prüfen, bevor er Teil der gespeicherten Tabelle wird.

### Entwurfsspalte

Eine gültige Berechnung erscheint mit grauem Entwurfslabel und gestricheltem Rand. Add calculation übernimmt sie; Cancel entfernt sie.

### Spaltenbezüge

Wählen Sie Spalten aus den Vorschlägen, besonders bei gleichen Überschriften. Eine entfernte Bezugsspalte erzeugt einen Fehler.

### Werte und Funktionen

Eine leere erste Zeile liefert eventuell keine Vorschau. Rechenoperationen brauchen Zahlen; NUM() kann formatierten Zahlentext umwandeln. SUM() verwendet alle Datenzeilen.

WEITERFÜHRENDE EMPFEHLUNGEN

## Alle Funktionen entdecken

Wähle Funktion verwenden in einer Wertauswahl, um alle unterstützten Funktionen mit Beschreibungen, geführten Argumenten und Beispielen zu finden. Kombiniere sie mit Rechenoperationen, gruppierten Berechnungen oder Bedingungen. Unter Erweitert kannst du Formeln direkt eingeben.

[**Ausdrucksfunktionen** Finden Sie Funktionen und Syntax für berechnete Spalten.](https://simpleasyty.com/de/simple-tables/docs/expression-functions/)[**Spaltendatentypen** Behalten Sie beim Sortieren und Filtern eine sinnvolle Reihenfolge der Werte.](https://simpleasyty.com/de/simple-tables/docs/data-type-column/)
