---
url: https://simpleasyty.com/de/guides/create-charts-from-sql/
language: de
---

Simple DB

# Ein wiederverwendbares Diagramm aus SQL erstellen

Prüfen Sie Frage und Daten, bevor Sie Farben wählen. Das Beispiel vergleicht Teamaufwand anhand bereits zusammengefasster Werte. So erkennen Sie versehentliches Zählen oder eine unerwünschte zusätzliche Aggregation.

Workflow aufbauen  20 Min. zum Ausprobieren

## Ihr Ergebnis

Ein Diagramm vergleicht 13 Stunden für Platform mit 3 Stunden für Support und wird als wiederverwendbare Quellansicht gespeichert.

## Bevor Sie beginnen

- Simple DB mit Chart-Ansichten und den vier guide_tasks-Datensätzen aus dem ersten SQL-Dashboard-Guide.

- Berechtigung zum Speichern einer Ansicht und Bearbeiten einer Confluence-Seite für die Veröffentlichung.

## Praxisbeispiel

Eine vorhandene Zusammenfassung: zwei Teams, 16 Stunden

```sql
SELECT team, SUM(hours) AS hours
FROM guide_tasks
GROUP BY team
ORDER BY hours DESC;
```

1

## Das SQL-Ergebnis prüfen

Führen Sie das Beispiel aus: Es liefert zwei Zeilen. team ist Kategorie, hours Messwert. Da SQL bereits eine Zeile pro Team liefert, muss das Diagramm 13 und 3 bewahren statt einen Datensatz je Team zu zählen.

2

## Den Diagrammeditor öffnen

Erstellen Sie eine Chart-Ansicht. Erkunden Sie Suggested Charts und lesen Sie, welche Zusammenfassung jeder Vorschlag erzeugt. Vergleichen Sie bei Bedarf Darstellungen der vorhandenen Zusammenfassung oder ordnen Sie Kategorie und Messwert selbst zu.

3

## Data vor Style prüfen

Kontrollieren Sie Dateneinstellungen und Vorschautabelle. Prüfen Sie Gruppen, Berechnungen, Filter, Sortierung und Top N vor der Übernahme. Ein Diagramm kann Kategorien nicht zurückholen, die SQL oder Dateneinstellungen bereits ausgeschlossen haben.

4

## Eine passende Darstellung wählen

Verwenden Sie Balken mit team als Kategorie und hours als Wert. Linien eignen sich für geordnete Trends; andere Darstellungen brauchen passende Daten. Beschriften Sie den Messwert als Stunden, damit Leser ihn nicht mit einer Anzahl verwechseln.

5

## Werte und fehlende Felder validieren

Vergleichen Sie Diagramm, Vorschau und SQL: Platform 13, Support 3, zusammen 16 Stunden. Wenn Quellspalten geändert oder entfernt werden, reparieren Sie die Zuordnung ausdrücklich. Ein noch gezeichnetes Diagramm beweist keine richtige Ersatzzuordnung.

6

## Die Ansicht speichern

Wenden Sie Einstellungen an und speichern Sie Chart auf der Abfrage. Wählen Sie Quelle und gespeicherte Ansicht in einem Simple-DB-Makro und veröffentlichen Sie. Nach Quelländerungen vergleichen Sie SQL und Diagramm erneut.

## Ergebnis überprüfen

- Die Kategorien zeigen 13 und 3 statt 1 und 1.

- Die Datentabelle erklärt alle angezeigten Kategorien und ausgeschlossenen Zeilen.

- Das gespeicherte Diagramm steht im Makro ohne Warnungen zu fehlenden Spalten bereit.

## Wenn etwas nicht wie erwartet aussieht

### Jeder Balken zeigt 1

Vermutlich werden Zeilen gezählt. Wählen Sie hours als Messwert und prüfen Sie die Aggregation der bereits zusammengefassten Quelle.

### Eine Kategorie fehlt

Prüfen Sie SQL-WHERE, Diagrammfilter und Top N. Die Vorschautabelle hilft, die Ausschlussstelle zu finden.

## In der Dokumentation weiterlesen

- [Suggested Charts](https://simpleasyty.com/de/simple-db/docs/suggested-charts/)

- [Diagrammdaten](https://simpleasyty.com/de/simple-db/docs/chart-data/)

- [Typen und Zuordnung](https://simpleasyty.com/de/simple-db/docs/chart-types/)

- [Übungsdaten erstellen](https://simpleasyty.com/de/guides/create-sql-dashboard-in-confluence/)

## Fragen zu diesem Workflow

**Sollte SQL oder das Diagramm aggregieren?** 

Beides kann passen. Prüfen Sie das Gesamtergebnis und vermeiden Sie, eine SQL-Zusammenfassung unbeabsichtigt erneut als Zeilenanzahl auszuwerten.
