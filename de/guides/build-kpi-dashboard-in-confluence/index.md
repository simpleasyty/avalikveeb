---
url: https://simpleasyty.com/de/guides/build-kpi-dashboard-in-confluence/
language: de
---

Simple DB

# Eine KPI-Übersicht aus SQL-Ergebnissen erstellen

Eine KPI-Übersicht ist hilfreich, wenn Wert und Ziel zusammen eine klare Bedeutung haben. Konfigurieren Sie die Darstellung mit einer kleinen geprüften Abfrage und ersetzen Sie Konstanten anschließend durch Aggregate Ihrer Daten.

Workflow aufbauen  20 Min. zum Ausprobieren

## Ihr Ergebnis

Eine wiederverwendbare Metrics-Ansicht mit 11 freigegebenen Kontrollen bei Ziel 12 und einer separaten Anzahl offener Risiken.

## Bevor Sie beginnen

- Simple DB mit Metrics-Ansichten und Berechtigung zum Speichern einer Abfrage oder Ansicht.

- Ein positives Ziel und eine vereinbarte Bedeutung von Higher is better oder Lower is better.

## Praxisbeispiel

Eine reine Leseabfrage mit bekannten Werten

```sql
SELECT 11 AS approved_controls,
       12 AS required_controls,
       2 AS open_risks;
```

1

## Numerische Zusammenfassungen abfragen

Führen Sie das SELECT aus und prüfen Sie eine Zeile mit drei numerischen Spalten. Aggregieren Sie später reale Datensätze zuerst in SQL. Columns liest ausgewählte Zahlen aus der ersten Ergebniszeile.

2

## Eine Metrics-Ansicht erstellen

Wählen Sie New view → Metrics und behalten Sie Columns. Wählen Sie approved_controls und open_risks, aber nicht required_controls als Kachel: Dieser Wert wird das Ziel der ersten Kachel. Vergeben Sie verständliche Titel und Beschreibungen.

3

## Ein sinnvolles Ziel konfigurieren

Setzen Sie für approved_controls Ziel 12, Higher is better und Gauge oder Progress bar. Der Wert beträgt 11, der Fortschritt etwa 91,7 %. Das Zahlenformat Percent verändert die Darstellung und ersetzt keine Zielberechnung.

4

## Risiken separat einstellen

Zeigen Sie open_risks als Integer. Bei einer echten Obergrenze verwenden Sie ein positives Ziel und Lower is better. Mehr Risiken werden dann ungünstig interpretiert. Spaltenbezogene Einstellungen erlauben unterschiedliche Vergleiche und Formate für Abschluss und Risiko.

5

## Rows für Kategorien verwenden

Steht jede SQL-Zeile für ein Team oder eine Region, wählen Sie Rows und ordnen Sie Beschriftung, Zahlenwert und optional Zeilenziel zu. Aggregieren Sie Kategorien in SQL. Metrics ist schreibgeschützt und zeigt höchstens 48 Kacheln.

6

## Die Übersicht speichern und veröffentlichen

Wenden Sie Einstellungen an und speichern Sie die Ansicht auf der Abfrage. Wählen Sie diese Quelle und Ansicht in einem Simple-DB-Makro, prüfen Sie die Vorschau und veröffentlichen Sie. Vergleichen Sie die Zahlen mit SQL und testen Sie mit einem Leserkonto.

## Ergebnis überprüfen

- Die Kontrollkachel zeigt 11 bei Ziel 12; required_controls ist keine zusätzliche KPI.

- Ein Wert oberhalb des Ziels bleibt sichtbar, auch wenn der Fortschrittsbalken bei 100 % endet.

- Mehrere Ergebniszeilen werden aggregiert oder bewusst mit Rows dargestellt.

## Wenn etwas nicht wie erwartet aussieht

### Die KPI ignoriert einen Teil der Daten

Columns liest die erste Ergebniszeile. Aggregieren Sie in SQL oder verwenden Sie Rows mit eindeutiger Feldzuordnung.

### Das Ziel zeigt keinen Fortschrittsbalken

Prüfen Sie Zahlenwert, positives Ziel, gewählten Vergleich und die Anzeige Gauge oder Progress bar.

## In der Dokumentation weiterlesen

- [Metrics-Einstellungen](https://simpleasyty.com/de/simple-db/docs/metric-results/)

- [Ansicht speichern](https://simpleasyty.com/de/simple-db/docs/result-views/)

- [In SQL aggregieren](https://simpleasyty.com/de/simple-db/docs/sql-editor/)

- [Übersicht veröffentlichen](https://simpleasyty.com/de/simple-db/docs/macros/)

## Fragen zu diesem Workflow

**Können Leser Datensätze über KPI-Kacheln bearbeiten?** 

Nein. Metrics ist schreibgeschützt. Für Änderungen verwenden Sie eine geeignete Tabellen- oder Kartenansicht mit den erforderlichen Rechten.
