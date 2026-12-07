---
url: https://simpleasyty.com/de/simple-db/docs/sql-editor/
language: de
---

ABFRAGEN ERSTELLEN

# SQL schreiben und ausführen

Verwenden Sie SQL-Editor und geführten Builder für Forge SQL in Simple DB.

## Katalogquelle auswählen

Durchsuchen Sie Tabellen, Views und Abfragen und öffnen Sie ein Objekt, um Daten oder Definition zu prüfen. Schreiben Sie eine neue Abfrage im Editor oder öffnen Sie eine gespeicherte Abfrage, um sie weiterzubearbeiten.

## Eine Anweisung auf einmal ausführen

Simple DB validiert SQL und lässt pro Ausführung eine Anweisung zu. Die Engine verwendet den MySQL/TiDB-Dialekt von Forge SQL. Mit SELECT lesen Sie Daten; prüfen Sie generiertes oder geändertes SQL vor der Ausführung.

## SQL Builder verwenden

Der SQL Builder unterstützt Sie über eine geführte Oberfläche beim Erstellen unterstützter Anweisungen, einschließlich gängiger Tabellenoperationen. Der Builder erzeugt SQL für den Editor; prüfen Sie die Anweisung und führen Sie sie in Studio aus.

## Ausführungsergebnisse prüfen

Führen Sie eine Anweisung aus, um Zeilen oder eine Zusammenfassung der Operation in Results zu sehen. Bei SELECT können Sie die Ergebnisansicht wechseln. Speichern Sie nützliches SQL als Abfrage zur späteren Ausführung oder zum Einbetten auf Seiten.

## Beispiel: gefilterte Abfrage

Dieses Beispiel verwendet einen Platzhalternamen für Tabelle und Spalten. Ersetzen Sie diese durch Objekte und Felder aus Ihrem Katalog.

```sql
SELECT name, status
FROM projects
WHERE status = :status
LIMIT 100;
```

## Ausführung und Prüfung wählen

Über die Anweisungsauswahl aktuelle Anweisung, markiertes SQL oder alle Anweisungen ausführen. Run all unterstützt Vorder- und Hintergrundarbeit; Forge führt weiterhin einzelne Anweisungen aus. Format SQL bietet Restore SQL und Editor-Undo. Leseabfragen ermöglichen Ergebnisansichten, Schreiboperationen liefern betroffene Zeilen statt einer Ergebnistabelle.

## SQL Builder, View, AST und Ask Rovo

Wenn aktiviert, übernimmt SQL Builder markiertes SQL oder die gewählte Anweisung und wendet erzeugtes SQL im Editor an. CREATE TABLE und CREATE VIEW können die Relation direkt erstellen. View und AST sind installationsabhängige Prüfwerkzeuge. Ask Rovo benötigt zusätzlich die verfügbare Rovo-Integration des Hosts. Vorschläge vor der Ausführung prüfen; sie sind keine Erlaubnis für ungeprüfte Änderungen.
