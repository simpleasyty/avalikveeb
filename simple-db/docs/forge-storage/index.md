---
url: https://simpleasyty.com/simple-db/docs/forge-storage/
language: en
---

STORAGE & PRIVACY

# Storage in Forge

Understand what Simple DB saves in Forge SQL, Forge KVS and the browser—and what a page macro or export actually contains.

## Two stores, one workspace

SQL Studio and page macros work with the same installation’s data. Forge SQL stores the relational database; Forge KVS stores the catalog and supporting app records. Choosing a result view changes presentation, not the storage engine.

## What is stored where

Use this map when reviewing data handling or planning an import.

| Data | Stored in | Purpose |
| --- | --- | --- |
| SQL tables, views and rows | Forge SQL | Relational data queried by Studio and macros. |
| Saved queries, projects and result-view presets | Forge KVS | Catalog records and reusable presentation settings. |
| Permissions and background processes | Forge KVS | Object access settings, queued work and progress records. |
| Background SQL upload parts | Forge KVS | Staged SQL content used by the import process. |
| Macro configuration | Confluence page | Source references, parameters and display settings; not a copy of the database. |
| Workspace state | Browser storage | Open tabs, SQL drafts and UI state; loaded result sets are not persisted there. |
| CSV and SQL downloads | Your chosen destination | Files you manage outside Forge storage. |

## Separate installations, separate databases

A Confluence installation and a Jira installation do not share a database. Installing the app on another site does not copy your tables there. A macro points to a source in its installation; copying a page is not a database migration.

## Importing SQL adds data to these stores

A background import stages SQL upload parts in Forge KVS before executing statements against Forge SQL. Job progress is stored separately from the affected rows. An upload reaching 100% does not mean the SQL has finished. If execution stops at an error, earlier successful statements remain committed.

## What exports preserve

CSV exports query results, not a restorable database. Export SQL downloads editor text; Copy DDL gives a schema definition without its rows. Keep structure, data and supporting configuration in mind when planning a recovery workflow. A macro or saved result view is not a backup.

## Check access, residency and capacity

Sharing a page and granting source access are separate decisions. Hidden columns do not protect selected data. Use Data residency to review location, Access control to review permissions, and Capacity and performance for installation limits and measured results.

- [Data residency](https://simpleasyty.com/simple-db/docs/data-residency/)

- [Access control](https://simpleasyty.com/simple-db/docs/access-control/)

- [Capacity and performance](https://simpleasyty.com/simple-db/docs/capacity-and-performance/)

## Continue learning

- [**Data residency** Know where your app data is stored, what your administrator can verify, and which boundaries need a separate review.](https://simpleasyty.com/simple-db/docs/data-residency/)

- [**Database reliability and SQL limits** Understand Atlassian-managed database isolation, backups and the limits shared by each installation.](https://simpleasyty.com/simple-db/docs/storage-and-limits/)

- [**Import and export SQL and data** Bring compatible SQL scripts into Studio and export SQL text or query results.](https://simpleasyty.com/simple-db/docs/sql-import-export/)

- [**Background processes** Continue working while long SQL runs and template jobs progress in the background.](https://simpleasyty.com/simple-db/docs/processes/)

- [**Manage access to database objects** Control who can read and change tables, views, queries and projects.](https://simpleasyty.com/simple-db/docs/access-control/)

[Official Atlassian documentation](https://developer.atlassian.com/platform/forge/storage-reference/sql/)
