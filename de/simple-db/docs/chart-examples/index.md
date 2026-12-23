---
url: https://simpleasyty.com/de/simple-db/docs/chart-examples/
language: de
---

DIAGRAMME

# Praktische Beispiele mit Suggested Charts

Umsatztrend, Kategorienrangfolge, Zusammensetzung, Verteilung und Streudiagramm aus einem kleinen SQL-Datensatz erstellen.

## Eine kleine Übungstabelle vorbereiten

Die Anweisungen unten einzeln in Studio oder als Skript über Run all ausführen. Sie erstellen chart_sample_sales, fügen sechs Beispieldatensätze ein und wählen die Diagrammfelder aus. Einen unbenutzten Tabellennamen und ein Konto mit Erstellungs- und Schreibrechten verwenden. Sobald das letzte SELECT Zeilen liefert, New view → Chart wählen. Das Beispiel verwendet typisierte Datumswerte und numerische Kennzahlen.

```sql
CREATE TABLE chart_sample_sales (
  id INT PRIMARY KEY,
  sold_at DATE,
  region VARCHAR(16),
  channel VARCHAR(16),
  amount DECIMAL(10, 2),
  quantity INT
);

INSERT INTO chart_sample_sales
  (id, sold_at, region, channel, amount, quantity)
VALUES
  (1, '2026-01-05', 'North', 'Web', 120, 2),
  (2, '2026-01-12', 'South', 'Store', 80, 1),
  (3, '2026-02-03', 'North', 'Store', 180, 3),
  (4, '2026-02-18', 'South', 'Web', 100, 2),
  (5, '2026-03-07', 'North', 'Web', 240, 4),
  (6, '2026-03-21', 'South', 'Store', 160, 2);

SELECT sold_at, region, channel, amount, quantity
FROM chart_sample_sales;
```

## 1. Umsatz im Zeitverlauf verfolgen

Unter Suggested nach einer Idee für den Betrag im Zeitverlauf suchen. Die Auswahl hängt vom Ergebnis ab; fehlt diese Idee, Data → Group by → sold_at → Month und Values → amount → Sum einstellen. Unter Chart Line wählen, die Periode X und die Summe Y zuordnen.

Die Monatsbeträge sind Januar 200, Februar 280 und März 400, insgesamt 880. Diese Werte in der Vorschautabelle prüfen. Unter Style beispielsweise Monatlicher Beispielumsatz als Titel und ein passendes Zahlenformat wählen.

## 2. Regionen vergleichen und Datensätze prüfen

Einen Vorschlag für Betrag nach Region wählen oder selbst nach region gruppieren und amount summieren. Bar wählen und die Summe absteigend sortieren. North ergibt 540, South 340. North in der Vorschautabelle aufklappen, um seine drei Quellbeobachtungen zu prüfen.

Bei längeren Regionslisten nach absteigender Sortierung Only top N setzen. Other behalten, wenn der Rest weiterhin berücksichtigt werden soll. Für die Anzahl der Beobachtungen statt Umsatz Count of rows wählen: Beide Regionen haben drei.

## 3. Den Kanalmix vergleichen

Nach region, dann channel gruppieren und amount summieren. Stacked bar zeigt Regionssummen und Kanalbeiträge. Mit 100% stacked bar die Anteile unabhängig von der Gesamtgröße vergleichen.

Bei North entfallen 360 auf Web und 180 auf Store, bei South 100 auf Web und 240 auf Store. Ein 100%-Diagramm macht beide Regionsbalken gleich lang; Originalbeträge bleiben in der Tabelle hilfreich. Donut mit Slices = channel und Rings = region bietet eine weitere passende Darstellung.

## 4. Die Betragsverteilung prüfen

Unter Data amount nach Bereich statt exaktem Wert gruppieren und Count of rows wählen. Die Bereichsgrenzen an fachlich sinnvolle Schwellen anpassen. Mit Bar die Anzahl der Beobachtungen je Bereich vergleichen.

Beschriftungen und Anzahlen besonders an Grenzen in der Tabelle prüfen. Die Frage lautet, wie häufig bestimmte Beträge auftreten. Das unterscheidet sich von Betragssummen nach Region und vom Zählen eindeutiger Bestellungen nach einem Join.

## 5. Menge und Betrag gegenüberstellen

Einen Beziehungsvorschlag wählen, sofern angeboten, oder Zusammenfassungsgruppen und Werte entfernen und Scatter wählen. quantity X und amount Y zuordnen. Wenn eine kompatible Kategorieaufteilung verfügbar ist, region als Split by verwenden.

Jeder Punkt stellt eine Beispielbeobachtung statt einer Monatssumme dar. Der Vergleich mit der Trendansicht zeigt: Eine andere Frage ändert die Datengranularität. Bei mehr als 2.000 Beobachtungen den Stichprobenhinweis beachten.

## Eine vorhandene SQL-Zusammenfassung nutzen

Bei einem Ergebnis mit einer Zeile pro Monat und Summe den Monat X und die Summe Y zuordnen. Suggested kann alternative Darstellungen derselben Zusammenfassung anbieten. Die Monatssumme muss unter Data nicht erneut summiert werden.

Für eigene Verhältnisse Zähler und Nenner mit der richtigen Granularität in SQL berechnen. Beispielsweise SUM(amount) / NULLIF(SUM(quantity), 0) für Umsatz je Einheit verwenden, statt bei unterschiedlichen Mengen die Einzelzeilenpreise zu mitteln.

## Nützliche Ansichten behalten und teilen

Gewünschte Diagramme mit Apply übernehmen, die Beispielabfrage unter klarem Namen speichern und ihre Ergebnisansichten mit Write-Rechten speichern. Die detaillierte Table-Ansicht daneben behalten. Eine gespeicherte Chart-Ansicht über das Simple DB-Makro wiederverwenden und die Seite veröffentlichen.

Für einen größeren Ausgangsdatensatz die Vorlage Regional sales & VAT mit ihren Abfragen und Ansichten erkunden. Vorlagenobjekte können den gewählten Präfix verwenden; vor SQL-Abfragen die installierten Namen prüfen.

- [Suggested Charts](https://simpleasyty.com/de/simple-db/docs/suggested-charts/)

- [Ergebnisansichten erstellen und verwalten](https://simpleasyty.com/de/simple-db/docs/result-views/)

- [Vorlagen verwenden](https://simpleasyty.com/de/simple-db/docs/templates/)
