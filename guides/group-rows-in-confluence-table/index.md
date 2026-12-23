---
url: https://simpleasyty.com/guides/group-rows-in-confluence-table/
language: en
---

Simple Tables

# How to group rows in a Confluence table

Grouping turns repeated category values into sections readers can scan. It is useful for status reports, ownership lists, regional results, and operational queues.

Build a workflow  15 min to try

## What you will build

A task list organized by team, with group summaries and the underlying detail still available.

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

## Choose a useful group

Select a column with a manageable number of repeated values. Status, owner, team, region, and quarter are usually clearer than unique identifiers or free-form descriptions.

2

## Configure grouping

Edit the Simple Table, enable grouping, choose the first grouping column, add another level only when it improves comprehension, and select any group aggregations.

- 1Choose a categorical column

- 2Order group levels

- 3Configure expanded or collapsed behavior

- 4Add totals when useful

3

## Keep the result readable

Too many group levels can hide the actual records. Prefer one or two dimensions and use sorting to establish a stable order inside each group.

## Check your result

- Group by Team: Platform and Support each contain two records.

- Add Status as a second level only when readers need it; inspect Alpha within Platform → Open.

- Set Hours group aggregation to SUM and reconcile Platform 13 + Support 3 = 16. Test expansion and pagination.

## If something does not look right

### The table has nearly one group per row

Use a repeated category such as Team rather than a unique Task name. Remove levels that do not help a reader make a decision.

### Pagination seems to show fewer rows

Grouped pagination counts top-level groups. Expand a group to inspect its records instead of treating the page-size value as a raw-row count.

## Continue with the documentation

- [Grouping documentation](https://simpleasyty.com/simple-tables/docs/grouping/)

- [Aggregations by group](https://simpleasyty.com/simple-tables/docs/column-aggregation/)

## Questions about this workflow

**Can I group by more than one column?** 

Yes. Simple Tables documents multi-level grouping.

**Which columns are poor grouping choices?** 

Columns with mostly unique values or long free-form text usually create too many groups.
