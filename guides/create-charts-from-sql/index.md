---
url: https://simpleasyty.com/guides/create-charts-from-sql/
language: en
---

Simple DB

# Create a reusable chart from a SQL result

Choose the question and inspect the rows before choosing colors. This example compares effort by team using a result that is already summarized, making it easy to detect an accidental count or a second, unwanted aggregation.

Build a workflow  20 min to try

## What you will build

A chart comparing Platform's 13 hours with Support's 3 hours, saved as a reusable source view.

## Before you start

- Simple DB with Chart views and the four guide_tasks records from the first SQL dashboard guide.

- Permission to save a result view and edit a Confluence page if you want to publish the chart.

## Worked example

An already summarized result: two teams, 16 hours

```sql
SELECT team, SUM(hours) AS hours
FROM guide_tasks
GROUP BY team
ORDER BY hours DESC;
```

1

## Inspect the SQL result

Run the example and confirm two rows. team is the category and hours is the measure. Because the SQL already represents one row per team, the desired chart should preserve values 13 and 3 rather than count one record for each team.

2

## Open the chart workspace

Create a Chart view from the read result. Explore Suggested Charts and read the explanation of what each suggestion summarizes. Compare presentations of the existing summary when appropriate, or map the category and numeric value yourself.

3

## Review Data before Style

Inspect the Data configuration and the preview table. Check grouping, calculations, filters, sorting and top N before accepting the result. A presentation cannot restore categories removed by SQL or by a chart's data configuration.

4

## Choose a chart that answers the question

Use a bar chart for this two-team comparison and map team to categories and hours to values. Use lines for ordered trends or other presentations only when the dataset supports their meaning. Label the measure as hours so readers do not mistake it for a count.

5

## Validate values and missing fields

Check the chart against the preview table and the original SQL: Platform is 13, Support is 3, total effort is 16. If a source column changes or disappears, repair its mapping explicitly. Do not accept a replacement field just because the chart still draws.

6

## Save a reusable view

Apply settings and save the Chart view on the query source. Insert a Simple DB macro, select that query and choose the saved view, then publish. After a later source update, compare the SQL result and chart again before relying on the saved presentation.

## Check your result

- The chart shows two categories with values 13 and 3, not 1 and 1.

- The Data preview explains every displayed category and any excluded rows.

- The saved view can be selected in a page macro and renders without missing-column warnings.

## If something does not look right

### Every bar has value 1

The configuration is probably counting rows. Use the numeric hours measure and verify the aggregation against the already summarized source.

### A category disappears

Review SQL WHERE conditions, chart filters and top N. Then inspect the preview table to identify where that category was removed.

## Continue with the documentation

- [Suggested Charts](https://simpleasyty.com/simple-db/docs/suggested-charts/)

- [Chart data](https://simpleasyty.com/simple-db/docs/chart-data/)

- [Chart types and mappings](https://simpleasyty.com/simple-db/docs/chart-types/)

- [Create the practice dataset](https://simpleasyty.com/guides/create-sql-dashboard-in-confluence/)

## Questions about this workflow

**Should I summarize in SQL or in the chart?** 

Either can be appropriate, but inspect the combined result. When SQL already summarizes data, avoid unintentionally turning the summary back into row counts.
