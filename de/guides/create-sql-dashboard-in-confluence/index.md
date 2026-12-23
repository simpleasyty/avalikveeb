---
url: https://simpleasyty.com/de/guides/create-sql-dashboard-in-confluence/
language: de
---

Simple DB

# Das erste SQL-Dashboard in Confluence erstellen

Beginnen Sie vor Produktionsdaten mit vier Übungsaufgaben. Dieser Ablauf erstellt eine kleine Tabelle in Ihrer Installation und erklärt anschließend Parameter, gespeicherte Ansichten und Seitenmakros. Existiert guide_tasks bereits, verwenden Sie durchgehend einen neuen Übungsnamen.

Einsteigen  25 Min. zum Ausprobieren

## Ihr Ergebnis

Eine Confluence-Seite zeigt eine wiederverwendbare Aufgabenabfrage. Mit Open erscheinen Alpha und Gamma mit 8 und 3 Stunden.

## Bevor Sie beginnen

- Simple DB for Confluence ist installiert; Zugriff auf SQL Studio.

- Berechtigung zum Erstellen der Übungstabelle, Speichern einer Abfrage und Bearbeiten der Testseite; Leser benötigen später Quell-Read.

## Praxisbeispiel

Dieses SELECT mit status = Open ausführen

```sql
SELECT task, team, hours
FROM guide_tasks
WHERE status = :status
ORDER BY hours DESC;
```

1

## Einen kleinen Übungsdatensatz erstellen

Öffnen Sie Apps → Simple DB und SQL Studio. Führen Sie CREATE und INSERT unten getrennt und jeweils einmal aus. Dadurch entstehen guide_tasks und vier Datensätze in Ihrer Installation. Verwenden Sie bei vorhandener Tabelle durchgehend einen anderen Namen. Erneutes INSERT kollidiert mit den Primärschlüsseln.

```sql
CREATE TABLE guide_tasks (
  task VARCHAR(80) NOT NULL PRIMARY KEY,
  team VARCHAR(40) NOT NULL,
  status VARCHAR(20) NOT NULL,
  hours INT NOT NULL
);

INSERT INTO guide_tasks (task, team, status, hours)
VALUES ('Alpha', 'Platform', 'Open', 8),
       ('Beta', 'Platform', 'Done', 5),
       ('Gamma', 'Support', 'Open', 3),
       ('Delta', 'Support', 'Done', 0);
```

2

## Den Abfrageumfang prüfen

Führen Sie das SELECT des Praxisbeispiels mit Open für :status aus. Alpha und Gamma erscheinen nach Stunden sortiert. Mit Done und erneuter Ausführung erscheinen Beta und Delta. Parameter bestimmen die Datenbankauswahl einer Ausführung; Suche und Ansichtsfilter schränken nur bereits geladene Zeilen ein.

3

## Abfrage und Darstellung speichern

Speichern Sie die SQL-Abfrage mit Namen und behalten Sie :status als Platzhalter. Konfigurieren Sie eine Table-Ansicht und die Lesersteuerung. Wenden Sie Einstellungen an und speichern Sie die Ansicht auf der Quelle, wenn mehrere Makros sie verwenden sollen.

4

## Die gespeicherte Quelle einbetten

Fügen Sie auf einer Confluence-Seite Simple DB ein und wählen Sie die gespeicherte Abfrage. Binden Sie status zunächst fest an Open und wählen Sie die Tabellenansicht. Prüfen Sie die Vorschau, speichern Sie das Makro und veröffentlichen Sie die Seite.

5

## Leserentscheidungen festlegen

Ein Blockmakro kann unterstützte Parameter für eine erneute Abfrage durch Leser freigeben. Feste Werte eignen sich für einen definierten Bericht. Inline-Wertmakros bieten keine Leserparameter. Testen Sie Ansichtsfilter separat, damit ihre lokale Wirkung klar bleibt.

6

## Das Beispiel durch echte Daten ersetzen

Verwenden Sie anschließend echte Tabellen und explizite Spalten. Prüfen Sie App- und Quellrechte mit dem Leserkonto. Confluence- und Jira-Installationen haben getrennte Datenbanken; eine Abfrage einer Installation stellt deren Daten nicht automatisch in der anderen bereit.

## Ergebnis überprüfen

- Open liefert Alpha (8) und Gamma (3); Done liefert Beta (5) und Delta (0).

- Das veröffentlichte Makro mit festem Open entspricht Studio.

- Ein lokaler Ansichtsfilter verändert weder SQL noch unbemerkt die Startansicht anderer Leser.

## Wenn etwas nicht wie erwartet aussieht

### Ein Parameterwert fehlt

Behalten Sie :status im SQL und belegen Sie ihn im Parameterbereich oder Makro. Gewöhnliche SQL-Textliterale behalten ihre Anführungszeichen.

### Der Autor sieht Daten, ein Leser nicht

Prüfen Sie App- und Quellzugriff des Lesers. Ein normales veröffentlichtes Makro gewährt keine Datenbankrechte.

## In der Dokumentation weiterlesen

- [SQL-Editor](https://simpleasyty.com/de/simple-db/docs/sql-editor/)

- [Benannte Parameter](https://simpleasyty.com/de/simple-db/docs/sql-parameters/)

- [Gespeicherte Ansichten](https://simpleasyty.com/de/simple-db/docs/result-views/)

- [Seitenmakros](https://simpleasyty.com/de/simple-db/docs/macros/)

## Fragen zu diesem Workflow

**Erstellt das Beispiel Datenbankdaten?** 

Ja. Der erste Schritt erstellt guide_tasks und vier Datensätze. Bei vorhandener Tabelle wählen Sie einen eigenen Übungsnamen und führen jede Einrichtung nur einmal aus.
