---
url: https://simpleasyty.com/guides/build-kpi-dashboard-in-confluence/
language: en
---

Simple DB

# Build a KPI board from SQL results

A KPI board is useful only when the number and its target mean something together. Use a small, checked query to configure the presentation first, then replace the constants with aggregates from your own data.

Build a workflow  20 min to try

## What you will build

A reusable Metrics view showing 11 approved controls against a target of 12, plus a separate open-risk value.

## Before you start

- Simple DB with Metrics views available and permission to save a source query or view.

- A positive target and an agreed meaning for Higher is better or Lower is better.

## Worked example

A read-only query with known values

```sql
SELECT 11 AS approved_controls,
       12 AS required_controls,
       2 AS open_risks;
```

1

## Return numeric summary values

Run the sample SELECT in SQL Studio. Confirm one result row with three numeric columns. When you replace the constants with live data, aggregate many source records in SQL first; Columns mode reads selected numeric values from the first result row.

2

## Create a Metrics view

Choose New view and Metrics. Keep Columns as the source mode, select approved_controls and open_risks, and omit required_controls from the tiles because it will be the first tile's target. Give the selected columns clear display titles and descriptions.

3

## Configure a meaningful target

For approved_controls, set a fixed goal of 12, choose Higher is better and Gauge or Progress bar. The value is 11 and progress is approximately 91.7%. A percentage format changes number presentation; it is not a replacement for the goal calculation.

4

## Set the risk metric separately

Show open_risks as an Integer. If you have an actual ceiling, use a positive goal and Lower is better so a higher risk count is interpreted unfavorably. Per-column settings allow the completion and risk tiles to use different comparisons and formats.

5

## Choose Rows for category metrics

Use Rows mode when each SQL record represents a team or region. Map a label column, numeric value column and optional per-row goal. Aggregate by category in SQL and confirm the row count before presentation. Metrics is read-only and displays at most 48 tiles.

6

## Save and publish the board

Apply the settings and save the view on the source query. Insert a Simple DB macro on a page, select that source and view, review the preview and publish. Test the board with a reader account and compare the displayed numbers with the original query output.

## Check your result

- The approved-controls tile is 11 with goal 12; required_controls is not an accidental extra KPI.

- A numeric value above its goal remains visible even when the progress fill is capped at 100%.

- Multiple-row data is aggregated or deliberately shown in Rows mode, rather than silently relying on the first row.

## If something does not look right

### A KPI omits most of the data

Columns mode reads the first result row. Aggregate in SQL or switch to Rows with explicit field mappings.

### A target appears without a progress bar

Check that the value is numeric, the goal is positive, a comparison is selected and the goal display is Gauge or Progress bar.

## Continue with the documentation

- [Metrics settings](https://simpleasyty.com/simple-db/docs/metric-results/)

- [Save a result view](https://simpleasyty.com/simple-db/docs/result-views/)

- [Aggregate in SQL](https://simpleasyty.com/simple-db/docs/sql-editor/)

- [Publish a board](https://simpleasyty.com/simple-db/docs/macros/)

## Questions about this workflow

**Can readers edit database records through KPI tiles?** 

No. Metrics is a read-only presentation. Use an eligible table or card view with the appropriate permissions for record editing.
