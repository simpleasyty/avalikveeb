---
url: https://simpleasyty.com/simple-db/docs/storage-and-limits/
language: en
---

GETTING STARTED

# Database reliability and SQL limits

Understand Atlassian-managed database isolation, backups and the limits shared by each installation.

## An Atlassian-managed database

Forge provisions a dedicated database for each app installation. Atlassian manages the database infrastructure and periodic backups. These platform backups are not a Simple DB self-service restore feature or a guarantee that an exported CSV can restore your database.

## Per-installation capacity

Atlassian currently documents 200 tables and 1 GiB of stored data per production installation. These are platform totals, shared with the app’s own tables. Requests are limited to 1 MiB and responses to 4 MiB. Check the current Forge SQL reference before planning a large import.

## Design for the SQL engine

Use compatible MySQL/TiDB SQL and execute statements individually. JOINs are supported, but foreign keys and transaction control are not. Each statement commits independently. Split large operations into smaller batches and inspect failed statements before retrying.

## Continue learning

- [**Data residency** Know where your app data is stored, what your administrator can verify, and which boundaries need a separate review.](https://simpleasyty.com/simple-db/docs/data-residency/)

- [**Storage in Forge** Understand what Simple DB saves in Forge SQL, Forge KVS and the browser—and what a page macro or export actually contains.](https://simpleasyty.com/simple-db/docs/forge-storage/)

- [**Import and export SQL and data** Bring compatible SQL scripts into Studio and export SQL text or query results.](https://simpleasyty.com/simple-db/docs/sql-import-export/)

- [**Background processes** Continue working while long SQL runs and template jobs progress in the background.](https://simpleasyty.com/simple-db/docs/processes/)

- [**Manage access to database objects** Control who can read and change tables, views, queries and projects.](https://simpleasyty.com/simple-db/docs/access-control/)

[Official Atlassian documentation](https://developer.atlassian.com/platform/forge/storage-reference/sql/)
