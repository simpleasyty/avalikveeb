---
url: https://simpleasyty.com/simple-db/templates/star-wars/
language: en
---

Simple DB

# Star Wars sample — Simple DB

Learn relational SQL with planets, characters, films and a cast junction table.

Name in the app: `Star Wars sample` · Template version: 2.4.1

## Who it is for

Teams learning joins and query result views

## The business problem

A familiar fictional dataset makes one-to-many and many-to-many relationships easier to inspect before applying the same SQL techniques to business records.

## What you can do

- Join characters to their home planets.

- Inspect film and character relationships.

- Try the included leaderboard and aggregation queries.

## Included tables and data model

- `planets`

- `characters`

- `films`

- `film_characters`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `characters``planets`

- `film_characters``films`

- `film_characters``characters`

**Table definitions** 

```sql
CREATE TABLE planets (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(128) NOT NULL,
  climate VARCHAR(64) NULL,
  terrain VARCHAR(128) NULL,
  population BIGINT NULL,
  strategic_value INT NOT NULL DEFAULT 50,
  PRIMARY KEY (id),
  UNIQUE KEY uq_planets_name (name)
)
```

```sql
CREATE TABLE characters (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(128) NOT NULL,
  species VARCHAR(64) NULL,
  affiliation VARCHAR(64) NULL,
  homeworld_id INT NULL,
  power INT NOT NULL DEFAULT 50,
  hp INT NOT NULL DEFAULT 100,
  force_rating INT NOT NULL DEFAULT 0,
  threat_level VARCHAR(32) NOT NULL DEFAULT 'standard',
  PRIMARY KEY (id),
  UNIQUE KEY uq_characters_name (name),
  KEY idx_characters_homeworld (homeworld_id),
  KEY idx_characters_affiliation (affiliation)
)
```

```sql
CREATE TABLE films (
  id INT NOT NULL AUTO_INCREMENT,
  episode INT NOT NULL,
  title VARCHAR(255) NOT NULL,
  release_year INT NULL,
  director VARCHAR(128) NULL,
  rating DECIMAL(3, 1) NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_films_episode (episode)
)
```

```sql
CREATE TABLE film_characters (
  id INT NOT NULL AUTO_INCREMENT,
  film_id INT NOT NULL,
  character_id INT NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_film_character (film_id, character_id),
  KEY idx_fc_character (character_id)
)
```

```sql
CREATE VIEW film_cast AS
SELECT f.episode AS episode, f.title AS film, c.name AS character_name, c.species, c.power, c.force_rating, p.name AS homeworld
FROM film_characters fc
JOIN films f ON f.id = fc.film_id
JOIN characters c ON c.id = fc.character_id
LEFT JOIN planets p ON p.id = c.homeworld_id
```

```sql
CREATE VIEW characters_by_planet AS
SELECT p.name AS planet, p.climate, p.strategic_value, c.name AS character_name, c.affiliation, c.power
FROM planets p
LEFT JOIN characters c ON c.homeworld_id = p.id
```

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `film_cast` · SQL view

Result presentation: Cards, Table

- `characters_by_planet` · SQL view

Result presentation: Cards

- `character_power_leaderboard` · Saved query

Result presentation: Metrics, Chart

- `force_by_affiliation` · Saved query

Result presentation: Metrics, Chart

- `population_by_planet` · Saved query

Result presentation: Metrics, Chart

- `film_by_episode` · Saved query

Result presentation: Cards

- `characters_by_affiliation` · Saved query

Result presentation: Cards

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

### `character_power_leaderboard`

```sql
SELECT name, power, hp, force_rating, affiliation
FROM characters
ORDER BY power DESC, name
LIMIT 12
```

### `force_by_affiliation`

```sql
SELECT
  affiliation,
  SUM(force_rating) AS total_force,
  COUNT(*) AS members
FROM characters
WHERE affiliation IS NOT NULL
GROUP BY affiliation
HAVING SUM(force_rating) > 0
ORDER BY total_force DESC
```

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

```sql
INSERT INTO planets (id, name, climate, terrain, population, strategic_value) VALUES
  (1, 'Tatooine', 'arid', 'desert', 200000, 55),
  (2, 'Alderaan', 'temperate', 'grasslands, mountains', 2000000000, 92),
  (3, 'Naboo', 'temperate', 'grassy hills, swamps', 4500000000, 85),
  (4, 'Corellia', 'temperate', 'plains, urban', 3000000000, 78),
  (5, 'Kashyyyk', 'tropical', 'forests, jungles', 45000000, 70),
  (6, 'Endor', 'temperate', 'forest moon', 30000000, 65),
  (7, 'Hoth', 'frozen', 'ice plains, caves', 300, 60),
  (8, 'Bespin', 'temperate', 'gas giant, cloud city', 6000000, 74)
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
