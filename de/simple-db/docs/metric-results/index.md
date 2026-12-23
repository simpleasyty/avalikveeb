---
url: https://simpleasyty.com/de/simple-db/docs/metric-results/
language: de
---

SEITENMAKROS & ANSICHTEN

# KPI- und Kennzahlenansichten konfigurieren

SQL-Ergebnisse als KPI-Kacheln mit Zielen, Fortschrittsbalken und Messanzeigen darstellen.

## Eine Metrics-Ansicht erstellen

Eine SELECT-Abfrage in SQL Studio ausführen, New view wählen und Metrics als Darstellung auswählen. Metrics ist für Leseergebnisse ohne gesonderten Funktionsschalter verfügbar. Die Ausführungsbestätigung von INSERT, UPDATE oder DELETE wird damit nicht angezeigt.

Die Einstellungen mit Apply übernehmen und die Ergebnisansicht an ihrer Quelle speichern, um sie wiederzuverwenden. Auf einer Confluence-Seite das Makro Simple DB einfügen, die Quelle und die gespeicherte Ansicht wählen oder Metrics direkt im Makro konfigurieren. Das Makro speichern und die Seite veröffentlichen.

## Columns: eine Kachel je numerischer Spalte

Columns ist die Standardquelle für Kennzahlen. Sie liest ausgewählte numerische Spalten der ersten Ergebniszeile. Daten daher in SQL aggregieren, wenn die Kacheln mehrere Datensätze zusammenfassen sollen. Spalten für die Anzeige auswählen und anordnen.

Eine ausgewählte Spalte aufklappen, um Titel, Beschreibung, festes Ziel, Zieldarstellung, Zahlenformat und Vergleich festzulegen. Diese Einstellungen können je Kachel unterschiedlich sein.

## Rows: eine Kachel je Ergebniszeile

Rows wählen, wenn SQL einen Datensatz je Team, Land oder anderer Kategorie liefert. Beschriftungs- und Wertspalte zuordnen und optional eine Zielspalte für unterschiedliche Ziele je Zeile wählen. Ohne Zielspalte kann ein festes Ziel verwendet werden.

Im Modus Rows gelten Zahlenformat, Vergleich und Zieldarstellung für alle Kacheln. Mit SQL GROUP BY die Summen je Kategorie vor der Darstellung berechnen.

## Fortschritt mit einem Ziel vergleichen

Higher is better für Abschluss- oder Umsatzziele und Lower is better für Budgets oder Obergrenzen wählen. Ein positives Ziel setzen und Number only, Progress bar oder Gauge auswählen. Ohne Ziel und Vergleich zeigt die Kachel ihren Wert ohne Fortschrittsdarstellung.

Balken und Messanzeigen füllen sich entsprechend Wert geteilt durch Ziel; die Füllung endet bei 100 %, der angezeigte Wert darf das Ziel überschreiten. Der Vergleich bestimmt die Farbbedeutung: Das Erreichen eines Ziels ist bei Higher is better günstig, das Erreichen oder Überschreiten einer Obergrenze bei Lower is better ungünstig.

## Kacheln formatieren und anordnen

Auto, Number, Percent, Integer oder Humanized wählen. Humanized kürzt große Werte mit K, M, B oder T ab, etwa 1.56K. Im Modus Columns kann jede Kachel ein eigenes Format haben.

Eine bis fünf Kacheln je Zeile mit Comfortable oder Compact anordnen. Metrics ist schreibgeschützt und zeigt höchstens 48 Kacheln. Für die Bearbeitung von Datensätzen eine Tabellen- oder Kartenansicht verwenden.

## Beispiel: Freigaben vor dem Start

Diese eigenständige Abfrage erstellt oder ändert keine Daten. Columns wählen, approved_controls als Kennzahl behalten, den Titel auf Approved controls und das Ziel auf 12 setzen. Higher is better und Gauge wählen: Die Kachel zeigt 11 von 12. Für Live-Daten die Beispielkonstanten durch eine Aggregation eigener Prüfpunkte ersetzen.

```sql
SELECT 11 AS approved_controls, 12 AS required_controls;
```

## Beispiel: Ziele je Region

Dieses Beispiel liefert eine Region. Die Abfrage ausführen, Rows wählen und region als Label, actual als Value sowie target als Goal zuordnen. Higher is better und Progress bar wählen. Für eine Live-Übersicht mit unterschiedlichen Zielen aus eigenen Daten je Region eine Zeile liefern.

```sql
SELECT 'EMEA' AS region, 82 AS actual, 100 AS target;
```
