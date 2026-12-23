---
url: https://simpleasyty.com/guides/sort-table-in-confluence/
language: en
---

Simple Tables

# How to sort a table in Confluence

Confluence can sort native table rows for a viewer. Simple Tables adds sorting as part of a reusable interactive table configuration.

Get started  10 min to try

## What you will build

A task table that readers can order by effort or due date, with numbers and dates interpreted correctly.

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

## Sort a native Confluence table

Publish the page, locate the sort control in a header cell, and select it to change the visible row order. Atlassian notes that viewer-side ordering may be temporary unless the table is sorted while editing and then published.

- 1Make sure the table has a header row

- 2Choose the relevant column header

- 3Select again to change or clear the order

2

## Sort with Simple Tables

Open the Simple Table setup, confirm the column data types, publish the macro, and use the table headers to sort. Correct data types help numbers and dates sort by value rather than as plain text.

3

## Check the result

Test empty values, numbers, dates, and mixed text. If a column sorts unexpectedly, review its configured data type before changing the source data.

## Check your result

- Sort Hours ascending: Delta, Gamma, Beta, Alpha (0, 3, 5, 8).

- Sort Due ascending: Alpha, Gamma, Beta, Delta. Confirm the whole record moves together.

- Reload the published page and distinguish its saved configuration from your temporary reader choices.

## If something does not look right

### 8 appears before 30

Review the Number type and the original values. Remove currency or unit text only when it is not part of an identifier; keep codes as Text.

### The sort control is missing

Edit the macro and enable Sorting in Display. Check a normal column header rather than a pivot parent heading.

## Continue with the documentation

- [Sorting documentation](https://simpleasyty.com/simple-tables/docs/sorting/)

- [Column data types](https://simpleasyty.com/simple-tables/docs/data-type-column/)

## Questions about this workflow

**Can Confluence sort tables without an app?** 

Yes. Native Confluence tables provide header-based sorting for published tables.

**Why do numbers sometimes sort incorrectly?** 

Values treated as text sort lexicographically. Configure a number data type when numeric ordering is required.

## Sources

- [Atlassian native table guide](https://www.atlassian.com/software/confluence/resources/guides/best-practices/make-tables)
