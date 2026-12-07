---
url: https://simpleasyty.com/simple-db/docs/chart-results/
language: en
---

PAGE MACROS & VIEWS

# Configure charts from SQL results

Map query columns to bar, line, area, pie and donut charts where Chart is enabled.

## Availability and suitable data

Chart is an installation-controlled visualization and is disabled by default in the feature registry. It appears only when enabled and eligible for the source. Its presence in the code does not mean every installation offers it. Charts are read-only presentations of loaded query results.

## Choose shape and mapping

In Chart settings choose XY for bar, line or area, or Pie for pie and donut. Columns as series uses one row per category with separate numeric value columns. Rows as series uses category, series-name and value columns. Map the appropriate result fields and check the preview.

## Compare series clearly

XY charts can stack series when they share categories. Aggregate and order data in SQL before presenting it, and choose meaningful category labels. A saved Chart view can be reused through the same result-view workflow when the installation supports it; changing a chart does not update source rows.
