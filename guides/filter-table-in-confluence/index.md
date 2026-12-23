---
url: https://simpleasyty.com/guides/filter-table-in-confluence/
language: en
---

Simple Tables

# How to filter a table in Confluence

Native tables focus on editing, formatting, and sorting. For interactive filtering of table rows, use a table app or another structured-data feature that supports filters.

Build a workflow  15 min to try

## What you will build

A reusable Open-tasks view and an understanding of the difference between saved defaults and a reader's local filters.

## Before you start

- Simple Tables installed on your Confluence site and permission to edit the example page.

- A small representative dataset. Use the same Task, Team, Status, Hours and Due headers throughout the exercise.

## Worked example

Four tasks you can use to reproduce the result

```
Task,Team,Status,Hours,Due
Alpha,Platform,Open,8,2027-01-15
Beta,Platform,Done,5,2027-02-01
Gamma,Support,Open,3,2027-01-20
Delta,Support,Done,0,2027-02-05
```

1

## Choose a source and verify four records

Paste the example into a Simple Table macro, or use Simple Table with Body around a native table. Keep Hours as Number, Due as Date and Status as an Enum or consistent text. Confirm four records before adding any conditions.

2

## Enable the search and filter controls

In Display, enable the search/filter bar. Use Search for a quick text match such as Alpha. Use Filter to compare a named column with a typed value; grouping organizes results but does not replace filtering.

3

## Build a useful query

In the settings preview, add Status is Open. To keep only larger open tasks, add Hours greater than 5 and connect the rules with AND. The example then contains Alpha only. OR would include any row matching either condition.

- 1Status is Open returns Alpha and Gamma.

- 2Status is Open AND Hours > 5 returns Alpha.

- 3Clear conditions before checking the unfiltered record count.

4

## Save the starting view

Set the default mode and conditions in the macro settings preview, then save the macro and publish the page. A reader can adjust search and filters locally without writing those choices back into the shared configuration.

5

## Check the scope of the result

These controls evaluate the table's resolved data; they do not edit the native table or original file. If you need records that the source has not supplied, change the source rather than trying a broader local filter. Hidden controls are presentation settings, not access permissions.

## Check your result

- Open returns two tasks; Open AND Hours > 5 returns one.

- Try an impossible condition, then clear it and recover all four records.

- Test the published page with a reader account; changing its filter must not change another reader's starting view.

## If something does not look right

### The rule finds no matches

Check the field's type, spelling, AND/OR connection and other active rules. Try the condition alone before combining it.

### A reader's filter disappears after reopening the page

Reader interactions are local. Put the intended shared starting query in the settings preview and publish the macro.

## Continue with the documentation

- [Table search](https://simpleasyty.com/simple-tables/docs/search-bar/)

- [Grouping](https://simpleasyty.com/simple-tables/docs/grouping/)

- [Column data types](https://simpleasyty.com/simple-tables/docs/data-type-column/)

## Questions about this workflow

**Do native Confluence tables provide spreadsheet-style header filters?** 

Native table functionality changes over time, but Atlassian documentation currently emphasizes editing, formatting, charts, and sorting. Verify the current editor for your site.

**Does Simple Tables filter the source data?** 

The search control changes the rendered rows for the reader; it does not rewrite the original source file.
