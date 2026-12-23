---
url: https://simpleasyty.com/simple-db/docs/access-control/
language: en
---

ACCESS & SECURITY

# Manage access to database objects

Control who can read and change tables, views, queries and projects.

## App access

Simple DB uses the site's app access gate to control who can enter the app. An administrator can review the app's access restrictions and the people or groups allowed to use it.

## Object-level access

Database objects have their own access policies. Grant read or write capabilities to the relevant users or groups, and review these policies when sharing a macro or project with a wider audience.

## Check access before publishing

The normal macro view reads its source using the current viewer’s permissions. An explicitly enabled public result on an anonymously readable page is a separate read-only publication. Since Simple DB 5.1.0, a signed-in visitor whose source read is denied can also see that authorized public result, without receiving source permissions. Test embedded results with the intended reader accounts.

- [Public-page reading and its requirements](https://simpleasyty.com/simple-db/docs/public-pages/)

## Projects organize; policies authorize

A project helps people find related objects in the catalog. Its object links do not replace the access policy on each table, view or query.
