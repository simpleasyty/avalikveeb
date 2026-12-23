---
url: https://simpleasyty.com/simple-db/docs/chart-examples/
language: en
---

CHARTS

# Worked examples with Suggested Charts

Build a revenue trend, a category ranking, a composition chart, a distribution and a scatter plot from one small SQL dataset.

## Prepare a small practice table

Run the statements below separately in Studio, or use Run all for the script. It creates chart_sample_sales, inserts six sample records and selects the chart fields. Use an unused table name and an account permitted to create and write it. After the final SELECT returns rows, choose New view → Chart. The example uses typed dates and numeric measures.

```sql
CREATE TABLE chart_sample_sales (
  id INT PRIMARY KEY,
  sold_at DATE,
  region VARCHAR(16),
  channel VARCHAR(16),
  amount DECIMAL(10, 2),
  quantity INT
);

INSERT INTO chart_sample_sales
  (id, sold_at, region, channel, amount, quantity)
VALUES
  (1, '2026-01-05', 'North', 'Web', 120, 2),
  (2, '2026-01-12', 'South', 'Store', 80, 1),
  (3, '2026-02-03', 'North', 'Store', 180, 3),
  (4, '2026-02-18', 'South', 'Web', 100, 2),
  (5, '2026-03-07', 'North', 'Web', 240, 4),
  (6, '2026-03-21', 'South', 'Store', 160, 2);

SELECT sold_at, region, channel, amount, quantity
FROM chart_sample_sales;
```

## 1. Follow revenue over time

Look for an amount-over-time idea in Suggested. The available list depends on the result; if this idea is not shown, configure Data → Group by → sold_at → Month and Values → amount → Sum. In Chart, choose Line and map the period to X and the sum to Y.

The monthly amounts are January 200, February 280 and March 400, totaling 880. Check these values in the preview table. In Style, use a title such as Monthly sample revenue and choose a suitable number format.

## 2. Compare regions and inspect the records

Select an amount-by-region suggestion, or group by region and sum amount manually. Choose Bar and sort the sum descending. North totals 540 and South 340. Expand North in the preview table to inspect its three source observations.

For a longer list of regions, set Only top N after sorting descending. Retain Other if the chart should still account for the remainder. For a count of observations instead of revenue, change the value to Count of rows: both regions have three.

## 3. Compare the mix of channels

Group by region, then channel, and sum amount. Choose Stacked bar to compare region totals and their channel contributions. Use 100% stacked bar to compare proportions while removing the difference in total size.

For North, Web contributes 360 and Store 180. For South, Web contributes 100 and Store 240. A 100% chart makes each region’s bar equally long; the original amounts remain useful in the table. Use Donut with Slices = channel and Rings = region for another compatible presentation.

## 4. Inspect the distribution of amounts

In Data, group amount by range rather than by exact value and choose Count of rows. Adjust the range boundaries if you need thresholds that matter to your team. Use Bar to compare how many observations fall into each range.

Check the labels and counts in the table, especially at a boundary. This answers how often different amounts occur. It differs from summing amounts by region and from counting unique orders after a join.

## 5. Explore quantity versus amount

Use a relationship suggestion when offered, or remove summary groups and values and choose Scatter. Map quantity to X and amount to Y. Use region as Split by if a compatible category split is available.

Each point represents one sample observation, rather than a monthly total. Compare this with the trend view: changing the question changes the grain of the data. For more than 2,000 observations, read the scatter sampling note.

## Use an existing SQL summary

For a result that already contains one row per month and total, choose the month as X and the total as Y. Suggested can offer alternative ways to draw that same summary. You do not need to sum the monthly total again in Data.

For custom ratios, compute the numerator and denominator at the correct grain in SQL. For example, use SUM(amount) / NULLIF(SUM(quantity), 0) for revenue per unit, rather than averaging per-row unit prices when quantities differ.

## Keep and share the useful views

Apply each chart you want to keep, save the sample query under a clear name, and save its result views with Write access. Keep the detailed Table view alongside them. Reuse a saved Chart view through the Simple DB macro and publish the page.

For a larger starting dataset, explore the Regional sales & VAT template and its supplied queries and views. Template objects can use your chosen prefix; inspect the installed names before writing SQL against them.

- [Suggested Charts](https://simpleasyty.com/simple-db/docs/suggested-charts/)

- [Create and manage result views](https://simpleasyty.com/simple-db/docs/result-views/)

- [Use templates](https://simpleasyty.com/simple-db/docs/templates/)
