---
url: https://simpleasyty.com/simple-db/docs/table-properties/
language: en
---

SQL STUDIO & CATALOG

# Inspect and change table properties

Use General, Columns, Constraints, Indexes, DDL and Restrictions, with the right permissions.

## Open Properties

Open a table in SQL Studio and choose Properties. Data opens its rows; Properties opens its catalog and schema details. General shows the name, type, column count, primary key, index count and your access. A description can be changed with Write access.

Open as SQL creates a separate SQL tab with a browsing SELECT for the relation. It does not open the CREATE definition; use DDL for that.

## Read the Columns grid

Columns reports Column, Type, Nullable, Key, Default and Extra. Review type lengths and precision, YES/NO nullability and engine key indicators such as PRI and MUL. PRI identifies a primary-key column; use Indexes for the complete index definition. Extra can show auto_increment. A dash means no value was reported for that cell.

## Add, edit or drop a column

Schema changes require Admin on the physical table. Use Add column or the column action menu. The form supports name, type, relevant length/precision/scale or ENUM values, default, nullability and applicable primary-key/auto-increment options. Required combinations are validated. Drop column asks for confirmation and removes stored values in that column; review dependent queries before confirming.

## Constraints and indexes

Constraints is a read-only summary of PRIMARY KEY and UNIQUE. Manage the definitions under Indexes. The index grid shows name, kind and ordered columns. With Admin access, use Add index, Edit, Drop index or Drop primary key where offered.

An index can cover multiple columns. Editing an index replaces it through DROP followed by ADD, without a transaction. If the replacement fails, inspect the current definition before retrying; the original index may already be removed.

## DDL, views and queries

DDL displays a read-only SQL definition with Copy DDL. Table DDL is for reconstructing structure, not backing up its rows. A SQL view exposes its columns and CREATE VIEW definition where the engine supplies it, but has no table-column editing, Constraints or Indexes panels.

A saved query instead provides General, Result views, Restrictions and SQL preview. A SQL view, saved query and result-view preset are three different objects.

## Permissions and reusable presentations

Read permits inspection. Write permits eligible description and saved result-view changes. Admin permits table schema changes and editing Restrictions. The Result views panel manages reusable presentations; it does not change SQL column types. Access to the app and the Confluence page are separate requirements.
