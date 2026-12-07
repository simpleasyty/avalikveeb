---
url: https://simpleasyty.com/simple-db/docs/processes/
language: en
---

GETTING STARTED

# Background processes

Continue working while long SQL runs and template jobs progress in the background.

## Send a run to the background

Use the background option for a multi-statement SQL run. The app queues a job and opens Processes so you can inspect its progress while continuing other work in Studio. Template installation and removal also use background jobs.

## What runs in parallel

You can keep working while queued jobs are processed. Within one SQL job, statements run in sequence, not simultaneously. Background work still shares the installation’s Forge quotas and does not add database capacity or transaction support. Avoid concurrent edits to the same tables.

## Review failures before retrying

Open a job in Processes to inspect status and individual statement outcomes. Use the available cancel or retry actions when appropriate. Canceling does not undo completed statements; review what already succeeded before retrying scripts that insert or change data.

## Understand upload, execution and partial completion

Large SQL files are prepared outside the editor and uploaded in bounded parts. The upload panel reports progress and allows cancellation before enqueue. Processes then reports execution progress, completed statements, affected rows and the last or failing statement. Upload completion is not execution completion. The first SQL error stops the import and earlier commits remain; a platform interruption can make the last write uncertain.

## Continue learning

- [**Data residency** Know where your app data is stored, what your administrator can verify, and which boundaries need a separate review.](https://simpleasyty.com/simple-db/docs/data-residency/)

- [**Storage in Forge** Understand what Simple DB saves in Forge SQL, Forge KVS and the browser—and what a page macro or export actually contains.](https://simpleasyty.com/simple-db/docs/forge-storage/)

- [**Database reliability and SQL limits** Understand Atlassian-managed database isolation, backups and the limits shared by each installation.](https://simpleasyty.com/simple-db/docs/storage-and-limits/)

- [**Import and export SQL and data** Bring compatible SQL scripts into Studio and export SQL text or query results.](https://simpleasyty.com/simple-db/docs/sql-import-export/)

- [**Manage access to database objects** Control who can read and change tables, views, queries and projects.](https://simpleasyty.com/simple-db/docs/access-control/)
