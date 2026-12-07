---
url: https://simpleasyty.com/de/simple-db/docs/quick-start/
language: de
---

ERSTE SCHRITTE

# Schnellstart

Erstellen Sie eine Tabelle, führen Sie eine Abfrage aus und fügen Sie Ergebnisse zu einer Confluence-Seite hinzu.

## Vorbereitung

Installieren Sie die App und prüfen Sie, ob Sie ihren Arbeitsbereich öffnen und die Confluence-Seite bearbeiten können, auf der Sie ein Makro hinzufügen möchten.

## Wählen Sie das Makro für Ihren Ausgangspunkt

### Simple-DB-Makro

Verwenden Sie das Simple-DB-Makro für eine Ergebnismenge aus einer Tabelle, View oder gespeicherten Abfrage. Wählen Sie die Quelle, geben Sie benötigte Parameter an und konfigurieren Sie eine Tabellen-, Karten- oder Kennzahlenansicht. Prüfen Sie die Vorschau.

### Simple-DB-value-Makro

Verwenden Sie Simple DB value, wenn ein Satz einen einzelnen skalaren Ergebniswert benötigt. Konfigurieren Sie Quelle und Wert im Inline-Makro. Für mehrere Zeilen oder interaktive Ergebnisfunktionen verwenden Sie das vollständige Simple-DB-Makro.

## Der praktische Unterschied

Das Simple-DB-Makro zeigt eine Ergebnismenge; Simple DB value zeigt einen Wert im Seitentext. Beide referenzieren Objekte der aktuellen Confluence-Installation.

## Den ersten Ablauf ausprobieren

### 1. Studio öffnen

Bitten Sie Ihre Atlassian-Administration, Simple DB für das verwendete Produkt zu installieren. Öffnen Sie Simple DB unter Apps in Confluence oder Jira und wechseln Sie zu Studio. Ihr Konto benötigt Zugriff auf die App.

Wählen Sie New SQL editor oder verwenden Sie + in der Tableiste. Führen Sie jede der folgenden Anweisungen einzeln mit Run aus. Das Beispiel erstellt eine neue Tabelle namens help_tasks. Falls diese bereits existiert, verwenden Sie durchgehend einen anderen Namen.

### 2. Eine Tabelle erstellen

Führen Sie diese Anweisung aus, um drei Spalten anzulegen. Die Spalte id ist der Primärschlüssel: Jede Zeile muss eine andere ID haben.

```sql
CREATE TABLE help_tasks (
  id INT NOT NULL PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  status VARCHAR(20) NOT NULL
);
```

### 3. Eine Zeile hinzufügen

Führen Sie diese Anweisung einmal aus, um eine Beispielaufgabe einzufügen. Bei erneuter Ausführung mit derselben ID tritt ein Fehler auf, da der Primärschlüssel eindeutig sein muss.

```sql
INSERT INTO help_tasks (id, title, status)
VALUES (1, 'Review onboarding', 'Open');
```

### 4. Daten auslesen

Führen Sie diese Abfrage aus. Das Ergebnis sollte eine Zeile enthalten: ID 1, Titel Review onboarding und Status Open.

```sql
SELECT id, title, status
FROM help_tasks
WHERE status = 'Open'
ORDER BY id
LIMIT 20;
```

### 5. Die Abfrage aufbewahren

Speichern Sie die SELECT-Anweisung über die Speicherfunktion des Editors als benannte Abfrage. Sie erscheint unter Queries im Browser und kann erneut geöffnet oder als Quelle für eine Einbettung verwendet werden.

Prüfen Sie vor dem Teilen den Zugriff auf die gespeicherte Abfrage und die gelesenen Daten. Die Anleitung zum Veröffentlichen zeigt, wie Sie das Ergebnis auf einer Seite oder in einem Vorgang anzeigen.
