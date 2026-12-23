---
url: https://simpleasyty.com/simple-db/docs/chart-data/
language: en
---

CHARTS

# Chart data, calculations and filters

Build the data behind your chart with nested groups, date periods, numeric ranges, calculations, filters and top N. Check each result against its contributing rows.

## Choose where to summarize

Start from individual records when you want the chart editor to explore different groupings. Start from a SQL summary when SQL already computes the figures you need. SELECT statements with GROUP BY or recognized aggregate functions are treated as summarized results for Suggested Charts.

For a summarized result such as one row per month with a revenue total, map the month and total directly in Chart. Adding a further Data grouping is a deliberate second aggregation. An average of monthly averages is not the average of all original records.

## The order of operations

Data settings run in this order on the loaded result. This explains why a filter changes every total and why a top N limit can retain an Other category.

| Stage | Effect |
| --- | --- |
| 1. Filter | Keep original result rows matching all chart filters. |
| 2. Group | Organize those rows by the chosen categories, periods or ranges. |
| 3. Calculate | Compute the selected values from each group’s contributing rows. |
| 4. Sort | Order the summary by the selected group or value. |
| 5. Limit | Keep the first N outer category groups, optionally combining the rest as Other. |

## Group categories and dates

In Data → Group by, choose a column. Add a second group for comparisons such as month split by region. The first group is the outer level; move groups up or down to change the hierarchy. Chart compatibility depends on this shape: most charts use one or two groups.

For dates, choose Year, Quarter, Month, Week or Day. Hour is offered for timestamps with times when the range permits it. The menu shows how many groups each period would produce. DB charts use UTC for date grouping and filtering, and weeks start on Monday. A timestamp near midnight can therefore belong to a different day from your local calendar.

## Group numbers into ranges

Numeric fields can group by exact value or by range. Exact values suit a small set of ratings or quantities. Ranges suit distributions such as order amounts or response times.

Start with the suggested equal-width ranges, then adjust the range boundaries with the multi-handle slider when you need meaningful thresholds. Equal-width ranges follow the current data span; custom boundaries keep the chosen interior thresholds. Check the group labels and counts in the preview table.

## Choose the calculation

Add a value, select a column and choose its calculation. Rename it to explain the measure to readers. Grouping without an explicit value adds Count of rows; the first real value replaces that automatic count.

| Calculation | Meaning |
| --- | --- |
| Count of rows | All contributing result rows, without requiring a value column. |
| Sum | Total of the numeric values in the group. |
| Average | Mean of the available numeric values. |
| Minimum / Maximum | Smallest / largest available numeric value. |
| Median | Middle numeric value; useful when outliers distort an average. |
| Count | Number of non-empty values in the chosen column. |
| Count distinct | Number of different non-empty values in the chosen column. |

## Keep the measure meaningful

Numbers support the numeric calculations and counts; other column types support counting and distinct counting. Empty values are excluded from value calculations, while zero is a value. Count of rows and Count of a nullable column can therefore differ.

Suggestions normally sum numeric amounts. Choose Average or Median yourself for ratings, durations or other non-additive measurements. Do not sum primary keys, percentages or already-computed averages just because they are numeric. Use SQL when you need a ratio of totals, a weighted average, a join or a custom formula.

## Filter before calculating

Add a filter or use the filter icon in a preview-table header. Enum and boolean columns offer checklists with counts under the other filters. Numeric columns offer a range, dates offer quick relative choices or a date range, and text offers contains. Edit an existing filter pill or remove it to broaden the result.

All chart filters must match. A date range includes its final day. Relative filters such as last 30 days are evaluated using the time supplied when the view is opened, in UTC; refresh or reopen the result for a new evaluation. These filters change the chart’s loaded data, not the database query or access permissions.

## Sort and keep the leading categories

Choose a summary column and direction under Sort. To show the largest categories, sort the relevant value descending before setting Only top N. Top N retains the first N groups in that order; it is not automatically a highest-value ranking.

Top N applies to the outer category group, rather than a date timeline. Keep Other enabled to combine the remaining groups, or turn it off to omit them. Other calculations are based on their contributing original rows, so an average is recalculated rather than formed by averaging group averages.

## Use the preview table as a working surface

The table shows the current summary, nested groups, totals and contributing source rows. Expand groups and load more rows in batches of 50. Other source fields can appear dimmed when they are not summary fields. Header controls mirror Data: sort, group, summarize and filter where applicable.

For an already-summarized table, use Chart’s X/Y mappings to change the presentation; grouping and summarize header shortcuts are not offered for those direct-summary looks. Expanding, paging and scrolling are temporary inspection state and do not alter the saved chart. During a suggestion trial, the table is read-only.

## When a grouping is unavailable

The editor avoids choices forecast to create more than 500 summary groups, including the combined size of nested groups. Choose a coarser date period, fewer ranges or fewer categories. Some constant or mostly empty columns are unavailable as useful groups; the picker explains why.

If a data change leaves no compatible chart, the editor can keep the data settings and ask for a suitable presentation. Check the note and Chart tab rather than assuming the data edit was lost. For large datasets, reduce the result in SQL before charting it.

- [Chart types and mapping](https://simpleasyty.com/simple-db/docs/chart-types/)

- [Storage and SQL limits](https://simpleasyty.com/simple-db/docs/storage-and-limits/)
