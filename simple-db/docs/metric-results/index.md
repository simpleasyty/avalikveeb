---
url: https://simpleasyty.com/simple-db/docs/metric-results/
language: en
---

PAGE MACROS & VIEWS

# Configure KPI and metric views

Turn SQL results into KPI tiles with targets, progress bars and gauges.

## Create a Metrics view

Run a SELECT query in SQL Studio, choose New view and select Metrics as the visualization. Metrics is available for read results without a separate feature switch. It does not display the receipt from an INSERT, UPDATE or DELETE.

Apply the settings, then save the result view on its source to reuse it. On a Confluence page, insert the Simple DB macro, select the source and choose the saved view, or configure a Metrics presentation in the macro. Save the macro and publish the page.

## Columns: one tile per numeric column

Columns is the default metric source. It reads selected numeric columns from the first result row, so aggregate your data in SQL when the tiles should summarize many records. Select and order the columns to include on the board.

Expand a selected column to set its title, description, fixed goal, goal display, number format and comparison. These settings can differ for every tile.

## Rows: one tile per result row

Choose Rows when SQL returns one record per team, country or other category. Map the label and value columns, and optionally a goal column for a different target on each row. A fixed goal can be used when there is no goal column.

Rows mode shares its number format, comparison and goal display across the board. Use SQL GROUP BY to calculate the category totals before presenting them.

## Compare progress with a target

Choose Higher is better for completion or revenue targets, or Lower is better for a budget or ceiling. Set a positive goal, then choose Number only, Progress bar or Gauge. Without a goal and comparison, the tile shows its value without a progress visualization.

Bars and gauges fill according to value divided by goal and cap their fill at 100%; the displayed value can exceed the goal. The comparison changes the color meaning: reaching the goal is favorable for Higher is better, while reaching or exceeding a ceiling is unfavorable for Lower is better.

## Format and arrange the board

Choose Auto, Number, Percent, Integer or Humanized. Humanized abbreviates large values with K, M, B or T, for example 1.56K. In Columns mode, each tile can have its own format.

Arrange one to five tiles per row with Comfortable or Compact density. Metrics is read-only and displays at most 48 tiles; use a table or card view when readers need to edit records.

## Example: launch controls

Run this standalone query; it does not create or change any data. Choose Columns, keep approved_controls as the metric, set its title to Approved controls and its goal to 12, then choose Higher is better and Gauge. The tile shows 11 of 12. Replace the sample constants with an aggregate over your own controls for a live result.

```sql
SELECT 11 AS approved_controls, 12 AS required_controls;
```

## Example: targets by region

This sample returns one region. Run the query, choose Rows and map region to Label, actual to Value and target to Goal. Select Higher is better and Progress bar. For a live board with different targets, return one row per region from your own data.

```sql
SELECT 'EMEA' AS region, 82 AS actual, 100 AS target;
```
