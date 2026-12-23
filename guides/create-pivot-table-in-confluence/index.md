---
url: https://simpleasyty.com/guides/create-pivot-table-in-confluence/
language: en
---

Simple Tables

# How to create a pivot table in Confluence

A pivot table summarizes repeated records by one or more categories. Start with clean row-based data where every column has a consistent meaning.

Go further  20 min to try

## What you will build

A Team × Status summary that reconciles to the original 16 hours, with a clear distinction between counts and sums.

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

## Prepare the source

Use one record per row. Keep categories such as region, owner, or status in separate columns, and store measurable values as numbers.

2

## Configure the pivot

Open the Simple Tables pivot configuration, select the row dimensions, choose the value column, apply the relevant aggregation, and review the generated summary.

- 1Choose categorical row fields

- 2Choose the numeric value

- 3Select sum, average, count, or another supported aggregation

- 4Check totals and empty categories

3

## Publish a readable summary

Use concise labels and avoid too many dimensions in a single view. If readers need the underlying records, link the pivot summary to a normal grouped table on the same page.

## Check your result

- Choose Team for rows, Status for columns, Hours for the value and SUM for the aggregation.

- Platform: Open 8, Done 5. Support: Open 3, Done 0. The total is 16.

- Switch to COUNT to answer a different question: each team contains two tasks. Return to SUM before sharing the hours report.

## If something does not look right

### The summary shows task counts instead of hours

Check both the value field and aggregation. COUNT answers how many records; SUM requires the numeric Hours column.

### Totals are larger than expected

Inspect the original records for duplicates and subtotal rows. A pivot aggregates every supplied record; it cannot determine which duplicates were accidental.

## Continue with the documentation

- [Pivot tables documentation](https://simpleasyty.com/simple-tables/docs/pivot-tables/)

- [Grouping aggregations](https://simpleasyty.com/simple-tables/docs/column-aggregation/)

## Questions about this workflow

**What data shape works best for a pivot table?** 

A flat record set with one row per event or item and separate categorical and numeric columns.

**Can I count rows instead of summing a number?** 

Yes. Count is one of the documented aggregation patterns.
