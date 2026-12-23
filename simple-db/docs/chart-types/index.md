---
url: https://simpleasyty.com/simple-db/docs/chart-types/
language: en
---

CHARTS

# Chart types and column mapping

Choose among ten chart presentations, see which fit your data and assign axes, values, splits or rings. Use Auto and guided fixes while shaping the result.

## Choose a type that fits the question

The Chart tab lists presentations that fit the current data and explains what other types need. A fix card can offer a specific data change to make a chart fit. Review and choose that fix rather than changing groups at random.

| Presentation | Best for | Data to prepare |
| --- | --- | --- |
| Bar | Comparing totals or ranking categories | One category or period and one value. |
| Grouped bar | Comparing measures or subcategories side by side | Several values, or a category split with one value. |
| Stacked bar | Showing a total and its contributing parts | An outer group, a category split and one additive value. |
| 100% stacked bar | Comparing composition independent of total size | A split and an additive value without negative amounts. |
| Line | Following a measure over time or ordered values | An ordered axis and one or more numeric values; optional split. |
| Area | Emphasizing the magnitude of an ordered trend | An ordered axis and numeric values. |
| Stacked area | Following an additive total and its parts over time | An ordered group, category split and one additive value. |
| Scatter | Exploring the relationship between two measures | Individual rows with numeric X and Y; optional category split. |
| Pie | Showing relative shares across discrete labels | Slice labels and non-negative numeric sizes. |
| Donut | Showing shares with an optional center total | The same data as pie; optional concentric rings. |

## Auto and an explicit choice

Auto chooses a fitting presentation as you change the data. Selecting a chart type or a suggestion makes an explicit choice. A saved chart opens with its chosen type rather than being replaced by Auto.

The choice stays where compatible. A later data change can require a different type, with an explanatory note, or leave a draft that needs mapping. Return to Auto if you want presentation selection to follow your data again. Undo also reverses type changes.

## Axes and series

For bar, line and area, choose X axis from the group or period labels, Y axis from the numeric measures and optional Split by from a category. With multiple Y values and no split, the measures become separate series. With a split, use the compatible single-value arrangement.

Orientation belongs to the Chart tab for bar, line and area. Horizontal bars are useful for long category labels. Line and area require an ordered axis; an arbitrary list of names is better compared with bars. A stacked chart needs values that can meaningfully be added.

## Scatter keeps individual observations

Assign a numeric X axis and Y axis. Use Split by to distinguish categories when appropriate. Scatter works on individual rows, so remove summary groups when you want each point to represent an original observation.

For example, plot an order’s quantity against its amount. A visible relationship is a way to explore the data, not proof of cause. Point size in Style changes the drawing size; this release does not provide a data-mapped bubble-size control.

## Slices, size and rings

For pie and donut, map Slices to a category or discrete date-period label and Size to the numeric value. Rings can split a second category into concentric rings. Multiple size measures without a split can also form separate rings, up to four.

Pie and donut use positive slice sizes: zero and negative values do not produce slices. For negative balances, use a bar or line chart. Even when a chart fits, check that comparing its sizes as shares makes business sense; a pie of unrelated averages is rarely a useful whole.

## If a column is renamed or removed

Saved charts refer to result-column names. Renaming a SQL alias or removing a selected field can produce Needs attention. Reopen the editor to see the missing column and where it was used.

Replace with… offers columns of the same kind, with likely matches identified. Choose a replacement explicitly, or use Remove from chart where offered. Neither happens automatically. The change is undoable; inspect the repaired preview, Apply and save the view. Keeping stable SQL aliases helps preserve saved charts.

- [Chart data and calculations](https://simpleasyty.com/simple-db/docs/chart-data/)

- [Style and reading charts](https://simpleasyty.com/simple-db/docs/chart-style/)
