---
url: https://simpleasyty.com/de/simple-db/templates/codegeist-2026-horizon/
language: de
---

Simple DB

# Codegeist 2026 — Project Horizon: Startbereitschaft — Simple DB

Die Startbereitschaft mit verknüpften Prüfpunkten, Nachweisen und Freigaben prüfen.

Name in der App: `Codegeist 2026 — Project Horizon` · Vorlagenversion: 1.0.0

## Für wen die Vorlage gedacht ist

Startverantwortliche sowie Betriebs-, Sicherheits- und Compliance-Teams

## Die geschäftliche Aufgabe

Eine Startentscheidung benötigt mehr als ein Statusetikett. Dieses fiktive Beispiel verbindet erforderliche Prüfpunkte mit Verantwortlichen, Nachweisen und Freigaben, um das letzte Hindernis und die Änderung am Ergebnis zu erkennen.

## Was Sie tun können

- Mit 11 von 12 erfüllten Pflichtprüfpunkten beginnen und die verbleibende Freigabe des Wiederherstellungstests finden.

- Die freigebende Person erfassen und den verknüpften Nachweis prüfen, bevor das aktualisierte Ergebnis bewertet wird.

- Gespeicherte Abfragen und Ansichten auf Confluence-Seiten wiederverwenden. Das Ergebnis unterstützt die Entscheidung, erteilt aber keine Startgenehmigung.

## Enthaltene Tabellen und Datenmodell

- `launches`

- `areas`

- `controls`

- `evidence`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `areas``launches`

- `controls``launches`

- `controls``areas`

- `evidence``controls`

- `control_context``controls`

- `launch_assessment``control_context`

**Tabellendefinitionen** 

```sql
CREATE TABLE launches (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(120) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  snapshot_date DATE NOT NULL,
  target_launch_date DATE NOT NULL,
  PRIMARY KEY (id)
)
```

```sql
CREATE TABLE areas (
  id INT NOT NULL AUTO_INCREMENT,
  launch_id INT NOT NULL,
  name VARCHAR(80) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_areas_launch (launch_id)
)
```

```sql
CREATE TABLE controls (
  id INT NOT NULL AUTO_INCREMENT,
  launch_id INT NOT NULL,
  area_id INT NOT NULL,
  code VARCHAR(32) NOT NULL,
  name VARCHAR(180) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  approval_status VARCHAR(24) NOT NULL DEFAULT 'Pending',
  approved_by VARCHAR(120) NULL,
  approval_note VARCHAR(500) NULL,
  PRIMARY KEY (id),
  KEY idx_controls_launch (launch_id),
  KEY idx_controls_area (area_id)
)
```

```sql
CREATE TABLE evidence (
  id INT NOT NULL AUTO_INCREMENT,
  control_id INT NOT NULL,
  result VARCHAR(24) NOT NULL,
  summary VARCHAR(800) NOT NULL,
  reviewed_on DATE NOT NULL,
  document_url VARCHAR(1024) NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_evidence_control (control_id)
)
```

```sql
CREATE VIEW control_context AS
SELECT c.id AS control_id, c.launch_id, c.area_id,
  COALESCE(a.name, 'Unassigned') AS area,
  c.code AS control_code, c.name AS control_name, c.owner_name,
  c.approval_status, c.approved_by, c.approval_note,
  e.result AS evidence_result, e.summary AS evidence_summary,
  e.reviewed_on, e.document_url,
  IF(a.id IS NOT NULL AND e.result = 'Passed'
    AND c.approval_status = 'Approved'
    AND LENGTH(TRIM(COALESCE(c.approved_by, ''))) > 0, 1, 0) AS control_ready,
  IF(a.id IS NULL, 'Area assignment missing',
    IF(e.id IS NULL, 'Evidence missing',
      IF(e.result <> 'Passed', 'Evidence has not passed',
        IF(c.approval_status <> 'Approved', 'Approval pending',
          IF(LENGTH(TRIM(COALESCE(c.approved_by, ''))) = 0,
            'Approver missing', 'Ready'))))) AS blocking_reason
FROM controls c
LEFT JOIN areas a ON a.id = c.area_id AND a.launch_id = c.launch_id
LEFT JOIN evidence e ON e.control_id = c.id
```

```sql
CREATE VIEW launch_assessment AS
SELECT l.id AS launch_id, l.name AS launch_name, l.owner_name,
  l.snapshot_date, l.target_launch_date,
  COUNT(cc.control_id) AS total_controls,
  COALESCE(SUM(cc.control_ready), 0) AS approved_controls,
  COUNT(cc.control_id) - COALESCE(SUM(cc.control_ready), 0) AS pending_controls,
  IF(COUNT(cc.control_id) = 0, 'No controls configured',
    IF(COUNT(cc.control_id) = COALESCE(SUM(cc.control_ready), 0),
      'Ready for launch review', 'Approval pending')) AS readiness
FROM launches l
LEFT JOIN control_context cc ON cc.launch_id = l.id
GROUP BY l.id, l.name, l.owner_name, l.snapshot_date, l.target_launch_date
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `control_context` · SQL-Ansicht

Ergebnisdarstellung: Tabelle

- `launch_assessment` · SQL-Ansicht

Ergebnisdarstellung: Tabelle

- `readiness_summary` · Gespeicherte Abfrage

Ergebnisdarstellung: Tabelle

- `approvals_by_area` · Gespeicherte Abfrage

Ergebnisdarstellung: Diagramm

- `launch_blockers` · Gespeicherte Abfrage

Ergebnisdarstellung: Tabelle

- `evidence_overview` · Gespeicherte Abfrage

Ergebnisdarstellung: Tabelle

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `readiness_summary`

```sql
SELECT launch_id, launch_name, readiness,
  approved_controls, pending_controls, total_controls, owner_name, snapshot_date
FROM launch_assessment
ORDER BY launch_id
```

### `approvals_by_area`

```sql
SELECT area,
  SUM(control_ready) AS approved_controls,
  COUNT(*) - SUM(control_ready) AS pending_controls
FROM control_context
WHERE launch_id = 1
GROUP BY area
ORDER BY area
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO launches (id, name, owner_name, snapshot_date, target_launch_date) VALUES
  (1, 'Project Horizon', 'Alex Morgan', '2026-12-14', '2026-12-18')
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
