---
url: https://simpleasyty.com/simple-db/templates/team-directory/
language: en
---

Simple DB

# Team directory — Simple DB

Connect people, teams and memberships to build a searchable directory inside Confluence.

Name in the app: `Team directory` · Template version: 1.9.0

## Who it is for

People operations and team leads

## The business problem

A flat staff list cannot express that one person belongs to several teams. A separate membership table keeps people and teams reusable.

## What you can do

- Browse the roster by team.

- Summarize headcount by location and team.

- Maintain people separately from their memberships.

## Included tables and data model

- `people`

- `teams`

- `team_members`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `teams``people`

- `team_members``teams`

- `team_members``people`

**Table definitions** 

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

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `roster_by_team` · SQL view

Result presentation: Cards, Table

- `headcount_by_location` · Saved query

Result presentation: Metrics, Chart

- `headcount_by_team` · Saved query

Result presentation: Metrics, Chart

- `active_headcount` · Saved query

Result presentation: Metrics, Inline value

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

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

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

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

## Install this template

- Ask a Confluence Cloud administrator to install Simple DB from Marketplace.

- Open Apps → Simple DB → Templates, find the template by its original catalog name and inspect the included objects.

- Choose Install, review the project, object-name prefix and sample-data options, then confirm. Open the installed objects in Studio.

- Adapt the sample records and queries. Review the impact and preserve your data before updating or replacing installed objects.

## Storage and access

Relational data uses Atlassian Forge SQL; supporting configuration uses Forge KVS. Access depends on app, object and page permissions. Confluence and Jira installations have separate databases. Review the linked storage, retention and access documentation before adding operational data.

## Related documentation

- [Use templates](https://simpleasyty.com/simple-db/docs/templates/)

- [Use named SQL parameters](https://simpleasyty.com/simple-db/docs/sql-parameters/)

- [Access and sharing](https://simpleasyty.com/simple-db/docs/access/)

- [Data residency](https://simpleasyty.com/simple-db/docs/data-residency/)

- [Storage in Forge](https://simpleasyty.com/simple-db/docs/forge-storage/)

## Simple DB

[View on Atlassian Marketplace](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Read or write a Marketplace review](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

Feedback is welcome from every user. Reviews are voluntary and are not tied to support or rewards.

[Contact support or share feedback](https://simpleasyty.com/support/)
