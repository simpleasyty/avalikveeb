---
url: https://simpleasyty.com/simple-db/docs/manage-objects/
language: en
---

SQL STUDIO & CATALOG

# Duplicate, rename and remove database objects

Manage table, view and saved-query lifecycle from the object browser.

## Duplicate with a purpose

Open an object’s action menu and choose Duplicate…. Give the copy a new name. For a table, choose Structure only or Structure + data. A duplicated SQL view still refers to its source tables; it is not a snapshot of their rows. A copied query keeps its SQL and description, but does not copy access grants. Review the new object’s Restrictions.

## Rename and reconnect

Use Rename… in the object menu and review the new name. SQL references and embedded configurations may depend on the original object or name; check affected queries and page macros after a change rather than assuming every dependency was rewritten.

## Delete deliberately

The browser provides Delete table, Delete view and Delete query for the relevant kind. Select objects to perform supported bulk deletion through Processes. Removing a table removes its stored data; removing a project link only changes organization. Check dependencies and confirmation text before deleting.

## Recover a missing macro source

If a source is removed, the macro shows Data source missing. Edit its settings and select an available source. Existing display and parameter settings are retained where possible, but the new source must provide compatible fields. Reconnecting a macro does not restore deleted database rows.
