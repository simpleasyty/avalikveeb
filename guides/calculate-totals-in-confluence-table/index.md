---
url: https://simpleasyty.com/guides/calculate-totals-in-confluence-table/
language: en
---

# How to calculate totals in a Confluence table

Simple Tables can calculate summary values in the table footer or within grouped sections, depending on whether you need one overall result or a result per category.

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

## Related Simple Tables documentation

[Footer aggregations](https://simpleasyty.com/simple-tables/docs/footer-aggregation/)[Group aggregations](https://simpleasyty.com/simple-tables/docs/column-aggregation/)[Number columns](https://simpleasyty.com/simple-tables/docs/data-type-column/)

## Frequently asked questions

**Why is a total not calculated?** 

The column may be configured as text or may contain values that cannot be interpreted as numbers.

**Can Simple Tables calculate an average?** 

Yes. Average is supported for both documented aggregation and expression workflows.

## Try the workflow in Confluence

Install Simple Tables from Atlassian Marketplace or continue with the linked documentation before deciding.

[View on Atlassian Marketplace](https://marketplace.atlassian.com/apps/1238229/simple-table-for-confluence)
