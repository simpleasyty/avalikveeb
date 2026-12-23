---
url: https://simpleasyty.com/simple-db/templates/confluence-comments/
language: en
---

Simple DB

# Confluence comment system — Simple DB

Explore a custom SQL comment dataset organized by page and space identifiers.

Name in the app: `Confluence comment system` · Template version: 1.8.0

## Who it is for

Teams building custom page-based data workflows

## The business problem

Some custom workflows need a queryable record of notes associated with a page. This template stores its own comment records; it does not import or synchronize Confluence native comments.

## What you can do

- Inspect recent custom comments.

- Aggregate counts by page and space.

- Reuse the included parameterized query examples.

## Included tables and data model

- `comments`

This template uses a single table; no inter-table relationship is required.

**Table definitions** 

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

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `recent_comments` · SQL view

Result presentation: Cards, Table

- `add_comment` · Saved query

Result presentation: Status

- `comments_by_page` · Saved query

Result presentation: Cards, Table

- `comments_by_space` · Saved query

Result presentation: Cards, Table

- `comment_count_for_page` · Saved query

Result presentation: Metrics, Inline value

- `comments_per_space` · Saved query

Result presentation: Metrics, Chart

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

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

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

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
