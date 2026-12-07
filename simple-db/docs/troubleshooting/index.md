---
url: https://simpleasyty.com/simple-db/docs/troubleshooting/
language: en
---

ADMINISTRATION & TROUBLESHOOTING

# Troubleshoot queries and page macros

Resolve common catalog, SQL, access and embedded-result problems.

## The object is missing from the browser

Check whether the browser is scoped to a project and switch to All objects to broaden the list. Confirm that the object still exists and that your account has read access.

## The SQL statement does not run

Check that the statement uses the Forge SQL MySQL/TiDB dialect, refers to catalog objects and fields that exist, and contains only one statement. For a parameterized query, provide a value for every named parameter.

## A macro cannot find its source

Edit the macro and reconnect it to a current table, view or query if its referenced object was renamed or removed. Review object read access for the people who view the page.

## Row editing is unavailable

Editing requires a writable source whose query lineage and primary keys can identify the underlying physical row. Aggregated or otherwise transformed query results may be read-only. Grouping also suppresses row editing in a table view.

## A page shows no result

Run the source in SQL Studio first. Check its filters and parameter bindings, then verify that the current page viewer can read the source object. Save the macro after updating its configuration.
