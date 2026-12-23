---
url: https://simpleasyty.com/de/simple-db/templates/star-wars/
language: de
---

Simple DB

# Star-Wars-Beispiel — Simple DB

Lernen Sie relationales SQL mit Planeten, Figuren, Filmen und einer Besetzungstabelle.

Name in der App: `Star Wars sample` · Vorlagenversion: 2.4.1

## Für wen die Vorlage gedacht ist

Teams, die Joins und Ergebnisansichten kennenlernen

## Die geschäftliche Aufgabe

Vertraute fiktive Daten machen Eins-zu-viele- und Viele-zu-viele-Beziehungen verständlich, bevor dieselben SQL-Techniken auf Geschäftsdaten angewendet werden.

## Was Sie tun können

- Figuren mit ihren Heimatplaneten verknüpfen.

- Beziehungen zwischen Filmen und Figuren prüfen.

- Ranglisten- und Aggregationsabfragen ausprobieren.

## Enthaltene Tabellen und Datenmodell

- `planets`

- `characters`

- `films`

- `film_characters`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `characters``planets`

- `film_characters``films`

- `film_characters``characters`

**Tabellendefinitionen** 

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

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `film_cast` · SQL-Ansicht

Ergebnisdarstellung: Karten, Tabelle

- `characters_by_planet` · SQL-Ansicht

Ergebnisdarstellung: Karten

- `character_power_leaderboard` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `force_by_affiliation` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `population_by_planet` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `film_by_episode` · Gespeicherte Abfrage

Ergebnisdarstellung: Karten

- `characters_by_affiliation` · Gespeicherte Abfrage

Ergebnisdarstellung: Karten

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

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

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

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
