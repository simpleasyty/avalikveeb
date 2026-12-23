---
url: https://simpleasyty.com/de/simple-db/templates/confluence-comments/
language: de
---

Simple DB

# Confluence-Kommentarsystem — Simple DB

Analysieren Sie eigene SQL-Kommentardaten nach Seiten- und Bereichskennungen.

Name in der App: `Confluence comment system` · Vorlagenversion: 1.8.0

## Für wen die Vorlage gedacht ist

Teams mit eigenen seitenbezogenen Datenprozessen

## Die geschäftliche Aufgabe

Eigene Prozesse benötigen manchmal abfragbare Notizen zu einer Seite. Diese Vorlage speichert eigene Kommentardatensätze; native Confluence-Kommentare werden weder importiert noch synchronisiert.

## Was Sie tun können

- Aktuelle eigene Kommentare prüfen.

- Anzahlen nach Seite und Bereich zusammenfassen.

- Die enthaltenen parametrisierten Abfragen wiederverwenden.

## Enthaltene Tabellen und Datenmodell

- `comments`

Diese Vorlage verwendet eine einzelne Tabelle; Beziehungen zwischen Tabellen sind nicht erforderlich.

**Tabellendefinitionen** 

```sql
CREATE TABLE comments (
  id INT NOT NULL AUTO_INCREMENT,
  title VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  space_id VARCHAR(64) NOT NULL,
  page_id VARCHAR(64) NOT NULL,
  user_id VARCHAR(128) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_comments_page (page_id),
  KEY idx_comments_space (space_id)
)
```

```sql
CREATE VIEW recent_comments AS
SELECT
  id,
  title,
  body,
  LEFT(body, 120) AS snippet,
  created_at,
  space_id,
  page_id,
  user_id
FROM comments
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `recent_comments` · SQL-Ansicht

Ergebnisdarstellung: Karten, Tabelle

- `add_comment` · Gespeicherte Abfrage

Ergebnisdarstellung: Status

- `comments_by_page` · Gespeicherte Abfrage

Ergebnisdarstellung: Karten, Tabelle

- `comments_by_space` · Gespeicherte Abfrage

Ergebnisdarstellung: Karten, Tabelle

- `comment_count_for_page` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Inline-Wert

- `comments_per_space` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `comments_by_page`

```sql
SELECT id, title, body, created_at, user_id
FROM comments
WHERE page_id = :page_id
ORDER BY created_at DESC
```

### `comments_by_space`

```sql
SELECT id, title, body, created_at, page_id, user_id
FROM comments
WHERE space_id = :space_id
ORDER BY created_at DESC
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO comments (id, title, body, created_at, space_id, page_id, user_id) VALUES
  (1, 'Kickoff note', 'Looks good for the pilot — please confirm owners before Friday.', '2026-09-01 09:15:00', 'space-demo', 'page-home', 'user-ada'),
  (2, 'Follow-up', 'Added acceptance criteria in the checklist section.', '2026-09-02 14:40:00', 'space-demo', 'page-home', 'user-linus'),
  (3, 'Space-wide tip', 'Use macros with context bindings so filters stay automatic.', '2026-09-03 11:05:00', 'space-demo', 'page-guide', 'user-ada'),
  (4, 'Question on scope', 'Does the pilot include the EU region, or only US for now?', '2026-09-08 16:20:00', 'space-demo', 'page-guide', 'user-grace'),
  (5, 'Sprint recap', 'Shipped the importer and fixed three edge cases in date parsing. Next up: bulk edit and a clearer error banner when a row fails validation.', '2026-09-10 10:00:00', 'space-eng', 'page-sprint-42', 'user-linus'),
  (6, 'Rollback plan', 'Documented the rollback steps — please review before the release window.', '2026-09-12 08:30:00', 'space-eng', 'page-release', 'user-grace'),
  (7, 'Perf idea', 'Caching the schema lookup cut cold-start time noticeably in staging.', '2026-09-15 13:10:00', 'space-eng', 'page-sprint-42', 'user-ada'),
  (8, 'Roadmap feedback', 'Customers keep asking for a calendar view — worth a spike next quarter.', '2026-09-17 15:45:00', 'space-product', 'page-roadmap', 'user-hopper'),
  (9, 'Launch checklist', 'Legal sign-off is done — waiting on final pricing copy.', '2026-09-20 09:00:00', 'space-product', 'page-launch', 'user-grace'),
  (10, 'Research link', 'Interview notes are in the research folder — five themes stood out.', '2026-09-22 12:25:00', 'space-product', 'page-roadmap', 'user-linus')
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
