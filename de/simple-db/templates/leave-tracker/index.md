---
url: https://simpleasyty.com/de/simple-db/templates/leave-tracker/
language: de
---

Simple DB

# Urlaubs- und Abwesenheitsübersicht — Simple DB

Prüfen Sie Urlaubskonten, Anträge und ausstehende Genehmigungen mit wiederverwendbaren Abfragen.

Name in der App: `Leave & PTO tracker` · Vorlagenversion: 2.3.1

## Für wen die Vorlage gedacht ist

Personalorganisation und Teamleitungen

## Die geschäftliche Aufgabe

Abwesenheitsanträge und Konten lassen sich mit einer eindeutigen Beziehung zu Person und Jahr leichter prüfen. Die Vorlage liefert Datensätze und Abfragen für einen eigenen Teamprozess.

## Was Sie tun können

- Anträge mit ausstehender Genehmigung prüfen.

- Anspruch mit erfasstem Verbrauch vergleichen.

- Die Beispielabfrage zur Genehmigung anpassen; eine Lohnabrechnungssynchronisierung ist nicht enthalten.

## Enthaltene Tabellen und Datenmodell

- `leave_balances`

- `leave_requests`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `leave_requests``leave_balances`

**Tabellendefinitionen** 

```sql
CREATE TABLE leave_balances (
  id INT NOT NULL AUTO_INCREMENT,
  employee_name VARCHAR(255) NOT NULL,
  employee_email VARCHAR(255) NOT NULL,
  year INT NOT NULL,
  entitlement_days DECIMAL(6, 1) NOT NULL,
  used_days DECIMAL(6, 1) NOT NULL DEFAULT 0,
  PRIMARY KEY (id),
  UNIQUE KEY uq_balance_email_year (employee_email, year),
  KEY idx_balance_name (employee_name)
)
```

```sql
CREATE TABLE leave_requests (
  id INT NOT NULL AUTO_INCREMENT,
  balance_id INT NOT NULL,
  leave_type VARCHAR(64) NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  days_requested DECIMAL(6, 1) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Pending',
  notes VARCHAR(512) NULL,
  requested_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  decided_at TIMESTAMP NULL,
  PRIMARY KEY (id),
  KEY idx_leave_balance (balance_id),
  KEY idx_leave_status (status)
)
```

```sql
CREATE VIEW pending_approvals AS
SELECT r.id, b.employee_name, r.leave_type, r.start_date, r.end_date, r.days_requested, r.requested_at
FROM leave_requests r
JOIN leave_balances b ON b.id = r.balance_id
WHERE r.status = 'Pending'
```

```sql
CREATE VIEW leave_balance_status AS
SELECT
  b.id,
  b.employee_name,
  b.year,
  b.entitlement_days AS goal,
  b.used_days AS actual,
  (b.entitlement_days - b.used_days) AS remaining
FROM leave_balances b
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `pending_approvals` · SQL-Ansicht

Ergebnisdarstellung: Karten

- `leave_balance_status` · SQL-Ansicht

Ergebnisdarstellung: Kennzahlen

- `leave_by_type` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `requests_by_status` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `pending_days_total` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Inline-Wert

- `approve_leave` · Gespeicherte Abfrage

Ergebnisdarstellung: Status

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `leave_by_type`

```sql
SELECT
  leave_type,
  SUM(days_requested) AS total_days,
  COUNT(*) AS request_count
FROM leave_requests
WHERE status <> 'Denied'
GROUP BY leave_type
ORDER BY total_days DESC
```

### `requests_by_status`

```sql
SELECT
  status,
  COUNT(*) AS request_count,
  SUM(days_requested) AS total_days
FROM leave_requests
GROUP BY status
ORDER BY FIELD(status, 'Pending', 'Approved', 'Denied')
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO leave_balances (id, employee_name, employee_email, year, entitlement_days, used_days) VALUES
  (1, 'Priya Shah', 'priya@example.com', 2026, 25.0, 9.0),
  (2, 'Noah Kim', 'noah@example.com', 2026, 25.0, 14.0),
  (3, 'Elena Soto', 'elena@example.com', 2026, 22.0, 6.0),
  (4, 'Omar Hassan', 'omar@example.com', 2026, 25.0, 22.0),
  (5, 'Lily Chen', 'lily@example.com', 2026, 20.0, 3.0),
  (6, 'Marcus Reed', 'marcus@example.com', 2026, 25.0, 11.0),
  (7, 'Aiko Tanaka', 'aiko@example.com', 2026, 24.0, 20.0),
  (8, 'Sofia Duarte', 'sofia@example.com', 2026, 22.0, 15.0)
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
