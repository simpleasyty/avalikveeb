---
url: https://simpleasyty.com/guides/calculate-totals-in-confluence-table/
language: en
---

Simple Tables

# How to calculate totals in a Confluence table

Simple Tables can calculate summary values in the table footer or within grouped sections, depending on whether you need one overall result or a result per category.

Build a workflow  15 min to try

## What you will build

A checked Hours total and per-team subtotals, without mixing row formulas with dataset aggregations.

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

## Choose the aggregation

Use sum for additive values, average for a representative mean, count for populated records, and minimum or maximum for range boundaries.

2

## Configure footer totals

Edit the table, open the column aggregation settings, choose the numeric column and aggregation, and enable the footer result. Verify that the column is configured as a number.

- 1Set the column type

- 2Choose the footer aggregation

- 3Select its display mode

- 4Test empty and zero values

3

## Calculate totals by group

Group by a category such as team or region and apply an aggregation to the value column. This produces a result for each group rather than only one table-wide total.

## Check your result

- Set Hours to Number and its footer aggregation to SUM: the example totals 16.

- Compare AVG = 4 and COUNT = 4 to understand their different meanings.

- Group by Team and configure the Hours group aggregation: Platform totals 13 and Support totals 3.

## If something does not look right

### A sum includes an existing Total row

Remove the precomputed total from the source dataset. Keep one task per row and let the footer or group calculate summaries.

### Blank and zero values look interchangeable

Check the source values before choosing an aggregation. Delta's 0 hours is a real numeric value; a blank means the value was not supplied.

## Continue with the documentation

- [Footer aggregations](https://simpleasyty.com/simple-tables/docs/footer-aggregation/)

- [Group aggregations](https://simpleasyty.com/simple-tables/docs/column-aggregation/)

- [Number columns](https://simpleasyty.com/simple-tables/docs/data-type-column/)

## Questions about this workflow

**Why is a total not calculated?** 

The column may be configured as text or may contain values that cannot be interpreted as numbers.

**Can Simple Tables calculate an average?** 

Yes. Average is supported for both documented aggregation and expression workflows.
