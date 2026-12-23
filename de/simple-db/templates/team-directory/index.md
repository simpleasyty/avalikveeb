---
url: https://simpleasyty.com/de/simple-db/templates/team-directory/
language: de
---

Simple DB

# Teamverzeichnis — Simple DB

Verbinden Sie Personen, Teams und Mitgliedschaften zu einem durchsuchbaren Verzeichnis in Confluence.

Name in der App: `Team directory` · Vorlagenversion: 1.9.0

## Für wen die Vorlage gedacht ist

Personalorganisation und Teamleitungen

## Die geschäftliche Aufgabe

Eine flache Mitarbeiterliste bildet mehrere Teammitgliedschaften nur unzureichend ab. Eine separate Zuordnungstabelle hält Personen und Teams wiederverwendbar.

## Was Sie tun können

- Das Verzeichnis nach Team durchsuchen.

- Personalbestand nach Standort und Team zusammenfassen.

- Personen unabhängig von Mitgliedschaften pflegen.

## Enthaltene Tabellen und Datenmodell

- `people`

- `teams`

- `team_members`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `teams``people`

- `team_members``teams`

- `team_members``people`

**Tabellendefinitionen** 

```sql
CREATE TABLE people (
  id INT NOT NULL AUTO_INCREMENT,
  full_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  role_title VARCHAR(128) NULL,
  location VARCHAR(128) NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Active',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_people_email (email),
  KEY idx_people_name (full_name),
  KEY idx_people_location (location)
)
```

```sql
CREATE TABLE teams (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  lead_person_id INT NULL,
  description VARCHAR(512) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_teams_name (name),
  KEY idx_teams_lead (lead_person_id)
)
```

```sql
CREATE TABLE team_members (
  id INT NOT NULL AUTO_INCREMENT,
  team_id INT NOT NULL,
  person_id INT NOT NULL,
  is_lead TINYINT(1) NOT NULL DEFAULT 0,
  joined_at DATE NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_team_person (team_id, person_id),
  KEY idx_tm_person (person_id)
)
```

```sql
CREATE VIEW roster_by_team AS
SELECT t.name AS team_name, p.full_name, p.role_title, p.location, p.status, tm.is_lead
FROM team_members tm
JOIN teams t ON t.id = tm.team_id
JOIN people p ON p.id = tm.person_id
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `roster_by_team` · SQL-Ansicht

Ergebnisdarstellung: Karten, Tabelle

- `headcount_by_location` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `headcount_by_team` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `active_headcount` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Inline-Wert

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `headcount_by_location`

```sql
SELECT
  location,
  COUNT(*) AS headcount
FROM people
GROUP BY location
ORDER BY headcount DESC, location
```

### `headcount_by_team`

```sql
SELECT
  t.name AS team_name,
  COUNT(DISTINCT tm.person_id) AS headcount
FROM teams t
LEFT JOIN team_members tm ON tm.team_id = t.id
GROUP BY t.id, t.name
ORDER BY headcount DESC, t.name
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO people (id, full_name, email, role_title, location, status) VALUES
  (1, 'Priya Shah', 'priya@example.com', 'Engineering Manager', 'Remote', 'Active'),
  (2, 'Noah Kim', 'noah@example.com', 'Senior Engineer', 'Berlin', 'Active'),
  (3, 'Elena Soto', 'elena@example.com', 'Product Manager', 'Madrid', 'Active'),
  (4, 'Omar Hassan', 'omar@example.com', 'Product Designer', 'Remote', 'Active'),
  (5, 'Lily Chen', 'lily@example.com', 'People Partner', 'Singapore', 'Active'),
  (6, 'Marcus Reed', 'marcus@example.com', 'Staff Engineer', 'NYC', 'Active'),
  (7, 'Sofia Alvarez', 'sofia@example.com', 'Growth Marketer', 'Madrid', 'Active'),
  (8, 'Jonas Weber', 'jonas@example.com', 'Data Analyst', 'Berlin', 'On leave'),
  (9, 'Aisha Rahman', 'aisha@example.com', 'Data Scientist', 'Singapore', 'Active'),
  (10, 'Tom Becker', 'tom@example.com', 'Software Engineer', 'Berlin', 'Active'),
  (11, 'Grace Liu', 'grace@example.com', 'Design Lead', 'NYC', 'Active'),
  (12, 'Diego Ruiz', 'diego@example.com', 'Technical Recruiter', 'Madrid', 'On leave'),
  (13, 'Hannah Park', 'hannah@example.com', 'Sales Engineer', 'NYC', 'Active'),
  (14, 'Ravi Menon', 'ravi@example.com', 'Software Engineer', 'Singapore', 'Active')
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
