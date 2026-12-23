---
url: https://simpleasyty.com/simple-db/docs/sql-editor/
language: en
---

WRITE QUERIES

# Write and run SQL

Use the SQL editor and guided builder to work with Forge SQL in Simple DB.

## Choose a catalog source

Browse Tables, Views and Queries, then open an object to inspect its data or definition. Use the editor for a new query, or open a saved query to continue working with its SQL.

## Run a statement or a script

Run the current statement, selected SQL or all statements from the editor. Run all can work in the foreground or background; each statement executes separately in sequence. The SQL engine follows Forge SQL's MySQL/TiDB dialect. Use SELECT to read data, and review generated or changed SQL before you run it.

## Use the SQL Builder

Open the SQL Builder for guided construction of supported statements, including common table operations. The builder produces SQL for the editor; check the statement and run it from Studio.

## Review execution results

SELECT returns rows that you can inspect in a result view. A successful SQL write shows a confirmation with the affected-row count and execution time. To inspect the stored rows after a write, open the table's Data tab or run SELECT. Save useful SQL as a query for later runs or page embeds.

## Example: a filtered query

This example uses a placeholder table and column name. Replace them with objects and fields from your own catalog.

```sql
SELECT name, status
FROM projects
WHERE status = :status
LIMIT 100;
```

## Choose what to run and inspect

Use the editor’s statement selection to run the current statement, selected SQL or all statements. Run all supports foreground or background work; Forge still executes individual statements. Format SQL offers Restore SQL and editor undo. Run a read query to create reusable result views; a write returns affected-row feedback rather than a result table.

## SQL Builder, View, AST and Ask Rovo

Where enabled, SQL Builder seeds from the selected statement or SQL and applies generated SQL back to the editor. Its CREATE TABLE and CREATE VIEW flows can create the relation directly. View and AST tabs are installation-controlled inspection tools. Ask Rovo also requires the host Rovo integration to be available; use its generated suggestions as SQL to review, not permission to run unchecked changes.
