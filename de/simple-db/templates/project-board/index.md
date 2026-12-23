---
url: https://simpleasyty.com/de/simple-db/templates/project-board/
language: de
---

Simple DB

# Projekt- und Aufgabenübersicht — Simple DB

Verbinden Sie Projekte und Aufgaben für offene Arbeit, Auslastung und Statusberichte.

Name in der App: `Project & task board` · Vorlagenversion: 2.3.0

## Für wen die Vorlage gedacht ist

Delivery-Verantwortliche und Projektteams

## Die geschäftliche Aufgabe

Projektlisten in unterschiedlichen Tabellen lassen sich schwer vergleichen. Die Verknüpfung von Aufgaben und Projekten schafft ein gemeinsames Berichtsmodell.

## Was Sie tun können

- Offene Aufgaben mit ihrem Projekt prüfen.

- Laufende Arbeit nach Status zusammenfassen.

- Die Beispieldaten für den eigenen Projektprozess anpassen.

## Enthaltene Tabellen und Datenmodell

- `projects`

- `tasks`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `tasks``projects`

**Tabellendefinitionen** 

```sql
CREATE TABLE projects (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Active',
  owner_name VARCHAR(255) NULL,
  start_date DATE NULL,
  target_date DATE NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_projects_status (status)
)
```

```sql
CREATE TABLE tasks (
  id INT NOT NULL AUTO_INCREMENT,
  project_id INT NOT NULL,
  title VARCHAR(255) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Todo',
  assignee_name VARCHAR(255) NULL,
  due_date DATE NULL,
  story_points INT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_tasks_project (project_id),
  KEY idx_tasks_status (status)
)
```

```sql
CREATE VIEW open_tasks AS
SELECT t.id, p.name AS project_name, t.title, t.status, t.assignee_name, t.due_date, t.story_points
FROM tasks t
JOIN projects p ON p.id = t.project_id
WHERE t.status <> 'Done'
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `open_tasks` · SQL-Ansicht

Ergebnisdarstellung: Karten

- `tasks_by_status` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `tasks_by_project` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `wip_metrics` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `tasks_by_status`

```sql
SELECT status, COUNT(*) AS task_count
FROM tasks
GROUP BY status
ORDER BY FIELD(status, 'Todo', 'Doing', 'Blocked', 'Done')
```

### `tasks_by_project`

```sql
SELECT
  p.name AS project_name,
  COUNT(t.id) AS task_count,
  COALESCE(SUM(t.story_points), 0) AS story_points
FROM projects p
LEFT JOIN tasks t ON t.project_id = p.id
GROUP BY p.id, p.name
ORDER BY task_count DESC, p.name
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO projects (id, name, status, owner_name, start_date, target_date) VALUES
  (1, 'Website relaunch', 'Active', 'Elena Soto', '2026-09-01', '2026-11-30'),
  (2, 'Q4 billing upgrade', 'Active', 'Priya Shah', '2026-10-01', '2026-12-15'),
  (3, 'Office move', 'Done', 'Lily Chen', '2026-05-01', '2026-07-01'),
  (4, 'Mobile app v2', 'Active', 'Omar Hassan', '2026-08-15', '2027-01-31'),
  (5, 'Data platform migration', 'On hold', 'Noah Kim', '2026-07-01', '2026-12-31')
```

## Diese Vorlage installieren

- Bitten Sie einen Confluence-Cloud-Administrator, Simple DB aus dem Marketplace zu installieren.

- Öffnen Sie Apps → Simple DB → Templates, suchen Sie nach dem ursprünglichen Katalognamen und prüfen Sie die enthaltenen Objekte.

- Wählen Sie Install, prüfen Sie Projekt, Namenspräfix und Beispieldatenoptionen und bestätigen Sie. Öffnen Sie die installierten Objekte in Studio.

- Passen Sie Beispieldaten und Abfragen an. Prüfen Sie vor Aktualisierung oder Ersetzung die Auswirkungen und sichern Sie benötigte Daten.

## Speicherung und Zugriff

Relationale Daten verwenden Atlassian Forge SQL; unterstützende Konfiguration verwendet Forge KVS. Zugriff hängt von App-, Objekt- und Seitenrechten ab. Confluence- und Jira-Installationen haben getrennte Datenbanken. Prüfen Sie Speicherungs-, Aufbewahrungs- und Zugriffsdokumentation vor dem Einsatz operativer Daten.

## Weiterführende Dokumentation

- [Vorlagen verwenden](https://simpleasyty.com/de/simple-db/docs/templates/)

- [Benannte SQL-Parameter verwenden](https://simpleasyty.com/de/simple-db/docs/sql-parameters/)

- [Zugriff und Freigabe](https://simpleasyty.com/de/simple-db/docs/access/)

- [Datenresidenz](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [Speicherung in Forge](https://simpleasyty.com/de/simple-db/docs/forge-storage/)

## Simple DB

[Im Atlassian Marketplace ansehen](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Marketplace-Rezensionen lesen oder schreiben](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

Feedback aller Nutzer ist willkommen. Rezensionen sind freiwillig und weder an Support noch an Belohnungen gebunden.

[Support kontaktieren oder Feedback geben](https://simpleasyty.com/de/support/)
