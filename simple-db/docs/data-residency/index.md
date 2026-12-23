---
url: https://simpleasyty.com/simple-db/docs/data-residency/
language: en
---

STORAGE & PRIVACY

# Data residency

Know where your app data is stored, what your administrator can verify, and which boundaries need a separate review.

## Your database stays on Atlassian infrastructure

Simple DB uses Forge SQL for relational data and Forge KVS for supporting records. You do not need a separate Simpleasyty-hosted database. Each Confluence or Jira installation has its own database.

## What the residency setting covers

Forge supports residency for its persistent hosted storage, including SQL and KVS. Eligible apps follow Atlassian’s hosting, pinning and migration controls. Simple DB has no region selector for individual tables.

- [Atlassian: Forge data residency](https://developer.atlassian.com/platform/forge/data-residency/)

## Administrator checklist

Use Atlassian Administration to verify the actual installation before recording a residency decision.

- Check the Confluence site’s data residency location.

- Check Simple DB’s app status as well as the host product. PINNED is the status to verify for in-scope app data in the selected location.

- When planning a move, review the app’s status and Atlassian’s current migration guidance; recheck the status after the move.

- Record the site, app, chosen location and date of verification. Contact support if the app status is unclear.

## Storage location and execution location

Residency concerns in-scope stored data. Atlassian notes that Forge invocations may sometimes execute outside the host product’s location for reliability and other platform needs. Do not interpret PINNED as a promise that every operation runs only in one region.

- [Atlassian: Forge data residency](https://developer.atlassian.com/platform/forge/data-residency/)

## Review exports and analytics separately

Downloaded CSV and SQL files are copies on your device or chosen destination, outside Forge’s hosted-storage controls. The app also declares Amplitude analytics connections separately from its SQL database. Review the privacy policy and your organization’s rules for those uses.

- [Privacy policy](https://simpleasyty.com/trust-center/privacy/)

## Continue learning

- [**Storage in Forge** Understand what Simple DB saves in Forge SQL, Forge KVS and the browser—and what a page macro or export actually contains.](https://simpleasyty.com/simple-db/docs/forge-storage/)

- [**Database reliability and SQL limits** Understand Atlassian-managed database isolation, backups and the limits shared by each installation.](https://simpleasyty.com/simple-db/docs/storage-and-limits/)

- [**Import and export SQL and data** Bring compatible SQL scripts into Studio and export SQL text or query results.](https://simpleasyty.com/simple-db/docs/sql-import-export/)

- [**Background processes** Continue working while long SQL runs and template jobs progress in the background.](https://simpleasyty.com/simple-db/docs/processes/)

- [**Manage access to database objects** Control who can read and change tables, views, queries and projects.](https://simpleasyty.com/simple-db/docs/access-control/)

[Official Atlassian documentation](https://developer.atlassian.com/platform/forge/data-residency/)
