---
url: https://simpleasyty.com/simple-db/docs/chart-style/
language: en
---

CHARTS

# Style and read charts

Make charts easier to understand with titles, labels, colors, axes and number formats. Learn how legends, missing values and display limits affect what readers see.

## Give the chart a clear title

Style starts with a chart title. Keep the automatic title, type your own or hide it. A useful title names the measure, grouping and scope, such as Net revenue by month — completed orders. The view name shown on its tab is a separate setting.

The Style tab only lists options supported by the selected chart. Change type, stacking, shape and orientation in Chart. Text changes commit when you leave the field or press Enter, so typing a title is one Undo step.

## Choose the details for each chart

Start with defaults, then show the details that help explain the comparison.

| Chart | Style options |
| --- | --- |
| Bar | Value labels; totals above stacked bars; color each category. |
| Line | Straight, smooth or stepped curve; points; break or connect gaps; value labels; automatic or zero-based Y range. |
| Area | Straight or smooth curve; break or connect gaps; soft or solid fill. |
| Scatter | Small, medium or large points; see-through points; automatic or zero-based Y range. |
| Pie / donut | Labels with value, percentage or name; full, half, quarter or custom arc; start position. |
| Donut | Optional total in the center. |

## Axes, legend and numbers

Cartesian charts offer axis titles and gridlines. Use meaningful measure names and units. Legend can be right, bottom or off; Auto places it to suit the available width and normally hides it for a single series.

Number format offers automatic, full numbers, compact thousands, currency and percentage; decimals can be automatic or 0, 1 or 2. Formatting changes labels, not calculations. DB’s current chart integration uses English defaults and USD for currency formatting; it does not infer a business currency from a column name. Confirm that these units fit your data.

## Use color consistently

Choose Atlassian, Vivid or Soft, or a custom palette color. Override individual category or series colors when you need a consistent meaning. A custom seed produces a solid color for one value or a range of shades for several values.

A value keeps its assigned color when another series is filtered or hidden. Date-axis bars normally use one measure color; Color each category enables per-label colors. Keep names and labels clear as well, so color is not the only cue. The chart follows the app’s light or dark theme.

## Explore a saved chart

Hover or focus chart marks to inspect their values. Where a series legend is shown, select an entry to temporarily hide or show that series; stacked charts restack accordingly. Pie and donut legends identify slices and do not offer that hide interaction.

These inspection actions do not save new chart settings or change SQL data. Use the editor to persist a different filter, mapping or presentation. The editor’s preview table and text summary provide another way to check what the picture represents.

## Read the display notes

The renderer adds notes when it simplifies a large result. These drawing limits are separate from Data → Only top N and from any SQL LIMIT.

- More than 12 series are reduced to the 12 largest with the rest combined as Other.

- Scatter plots above 2,000 observations show an evenly spaced sample, not every point.

- Pie and donut support up to four rings. Zero and negative slice sizes are omitted.

- Value labels are not drawn on grouped bars. Use the tooltip and axes instead.

- Missing values and zeros differ. Break or connect gaps changes how missing trend values are drawn; it does not invent observations.

## Handle an empty or changed result

No rows may mean that the source query returned nothing or chart filters excluded every loaded row. Check the source result, parameters and filter pills before changing the chart type.

Needs attention indicates a mapping or compatibility problem, such as a removed result column. Open the editor, repair the mapping and verify the preview. If a date or amount is not available in a suitable control, inspect its SQL result type and return typed data instead of preformatted text.

- [Column mapping and repair](https://simpleasyty.com/simple-db/docs/chart-types/)

- [Prepare chart data](https://simpleasyty.com/simple-db/docs/chart-data/)
