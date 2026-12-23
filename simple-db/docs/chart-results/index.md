---
url: https://simpleasyty.com/simple-db/docs/chart-results/
language: en
---

CHARTS

# Charts from SQL results

Turn query results into reusable charts. Start with Suggested Charts, refine the data and presentation, then share the view on a Confluence page.

## From a result set to a useful answer

A Chart view presents the rows returned by a table, SQL view or query. Use it to compare categories, follow a trend, inspect a distribution or explore a relationship between numbers. Keep several named Chart views alongside a detailed Table view on the same source.

The chart editor introduced in Simple DB 4.2.0 includes Suggested, Data, Chart and Style tabs. Chart is available for read results without a separate Charts feature switch. SQL writes use execution feedback rather than a chart.

## Create your first Chart view

In SQL Studio, open a table or run a SELECT query. Choose New view (+) above the results, then Chart. Give the view a useful name and optional description. The settings workspace shows the live chart and its data table beside the editor.

Start on Suggested and select an idea with a meaningful question: amount by month, records by status or a ranking by category. Inspect the preview and the calculation before choosing Apply. Double-click an existing result-view tab to configure it again.

- [How Suggested Charts works](https://simpleasyty.com/simple-db/docs/suggested-charts/)

## Four tabs, one chart

The tabs work on the same draft. A change to grouping or filtering updates both the preview and the data table.

| Tab | Use it to |
| --- | --- |
| Suggested | Explore ready-to-use ideas and alternative presentations, with a thumbnail and a reason for each. |
| Data | Choose groups, date periods, calculations, filters, sorting and top N. |
| Chart | Choose Auto or a chart type, check what fits, and map axes, values and series. |
| Style | Set the chart title, colors, labels, axes, legend and number formatting. |

## Check the rows behind the picture

The table below the editor preview shows the data produced by your chart settings. Expand a group to inspect its contributing rows and compare its totals. Header controls let you group, summarize, filter and sort without moving away from the table; they use the same settings as the Data tab.

The summary sentence describes the chart in words. Select one of its linked parts to reach the corresponding control. Undo reverses editor changes, including applying a suggestion. The editor supports up to 100 undo steps and Cmd/Ctrl+Z while working inside it.

## Apply, then save the reusable view

Apply updates the current result view. In Studio, use the save control on its tab to keep the view on the source query or table. A draft belongs to the current tab until saved; saving reusable source views requires Write access. Save an ad hoc query first if you want to keep its views.

A view name identifies the result-view tab. The chart title is separate and can be set under Style. Saving or removing a saved view keeps the tab order stable; draft views are visibly marked. Manage saved views and the default under Properties → Result views.

- [Save and manage result views](https://simpleasyty.com/simple-db/docs/result-views/)

## Show the chart on a Confluence page

Insert the Simple DB macro, select the source and its saved Chart view, or choose Chart while configuring the presentation. Review the parameters and preview, save the macro and publish the page. The Simple DB value macro is for a single inline value.

Saving a reusable source view and saving a macro are separate operations. Source-view changes made from the macro editor require Write and take effect independently of publishing the page. Anonymous pages also require the explicit public-reading workflow.

- [Embed results on a page](https://simpleasyty.com/simple-db/docs/macros/)

- [Public-page results](https://simpleasyty.com/simple-db/docs/public-pages/)

## Know which data the chart includes

Chart calculations and filters run on the SQL result that was loaded. They do not retrieve missing database rows or change the source SQL. WHERE and LIMIT still determine which records SQL returns. A chart summarizing a limited result is a summary of that subset.

Studio chart settings try to re-run the query for a fuller preview. If that fails, a notice explains that the preview uses the first loaded rows. Check the preview row count before trusting totals. Chart views are read-only and do not edit source records.

- [Prepare and summarize chart data](https://simpleasyty.com/simple-db/docs/chart-data/)

## Explore the chart guides

Start with suggestions, then use the reference guides when you need more control.

- [Suggested Charts: discover and try ideas](https://simpleasyty.com/simple-db/docs/suggested-charts/)

- [Data, calculations and filters](https://simpleasyty.com/simple-db/docs/chart-data/)

- [Chart types and column mapping](https://simpleasyty.com/simple-db/docs/chart-types/)

- [Style and reading charts](https://simpleasyty.com/simple-db/docs/chart-style/)

- [Worked chart examples](https://simpleasyty.com/simple-db/docs/chart-examples/)
