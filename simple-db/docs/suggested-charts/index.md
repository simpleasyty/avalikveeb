---
url: https://simpleasyty.com/simple-db/docs/suggested-charts/
language: en
---

CHARTS

# Suggested Charts

Discover useful questions in your query results. Suggested Charts proposes the grouping, calculation and chart together, with live previews you can refine and save.

## Start with a question, not an axis

Open a new Chart view and go to Suggested. Simple DB examines the available columns and values to propose meaningful ways to read the result: an amount over time, a breakdown by region, a count by status or a relationship between two numbers.

Each card contains a live miniature chart, a title, a short reason and the chart type. A suggestion can prepare the data as well as draw it: it may choose a date period, group a category, calculate a sum or count, sort the result and keep the leading categories. Review that preparation in Data and in the table below the preview.

## What the suggestions can discover

The ideas depend on the columns and values in the loaded result. The following are examples of questions the engine can propose, rather than a fixed menu that every query will show.

| Available data | Possible idea | What to verify |
| --- | --- | --- |
| Date and a numeric amount | Amount by month or another suitable period | Which date period and calculation were selected. |
| A few categories and a number | Amount by region as a donut or bar chart | Whether the numbers represent comparable parts. |
| Dates without an amount | Number of records over time | A row count counts result rows, such as order lines. |
| Date, category and amount | Monthly amount split by region | The groups, split and total being compared. |
| Many repeating categories and an amount | A ranking with leading categories and Other | The sort, top N and treatment of the rest. |
| Two categories and a number | A comparison split by a second category | Which category is the outer group. |
| Two numeric columns | A scatter plot of their relationship | Identifiers and codes are not meaningful measures. |
| Categories without an amount | Number of records by category | Whether rows or distinct entities answer the question. |

## Two ways to build on your data

From your columns proposes a complete approach from the source result, including a grouping and calculation when needed. For example, individual order rows can become a monthly revenue trend without writing another GROUP BY query.

For your table as it is offers different ways to draw the current summary while retaining that data shape. Other ideas from your columns explores different summaries of the original result. A query already summarized with GROUP BY or aggregate functions is recognized so its summary can be drawn directly; review the mapping before adding another aggregation.

## Read the shortlist

Suggested initially shows up to four cards. Use + N more to reveal the remaining ideas; there are at most six in a shortlist. The list favors useful, varied options rather than every possible combination. In use marks the suggestion currently applied when it still matches.

Dates, numbers, enum and boolean fields, repeated categories and the number of different values help determine the ideas. Constant columns, mostly empty columns, unique text identifiers and long free text are less useful for suggestions. A shorter list is normal for a simpler result.

## Select your first idea

When the editor has no chart, selecting a card applies it to the draft immediately. The preview, summary sentence and data table update together. You can compare cards directly while the chart remains the last suggestion applied and you have not customized it.

Selecting a suggestion does not save a source view. After choosing an idea, inspect Data for the calculation and filters, adjust Chart or Style as needed, then Apply and save the view from its Studio tab.

## Try an alternative to a chart you have customized

When a chart has been edited or loaded from a saved view, selecting another suggestion first opens a trial in the preview. The trial banner explains what it replaces, such as groups, values, sorting, top N or the chart type, and what it keeps. Filters and your title are retained; compatible style options are carried over.

Choose Use this to accept the trial as one undoable change. Choose Back to my chart to return. Escape or leaving Suggested also ends the trial. While trying an idea, the table shows that idea’s data and its editing controls are disabled; the summary sentence continues to describe your own chart until acceptance.

## Refine the idea without starting again

A suggestion is a starting point. Change Month to Quarter, replace Sum with Average, add a second category or narrow the date range. Use Chart to compare fitting types and Style to improve labels and colors.

Suggested Charts and Auto serve different purposes. A suggestion can select both a data preparation and a presentation. Auto in the Chart tab chooses a fitting presentation for the data settings you are working on. A chart you explicitly choose is kept where it fits; a data edit that makes it incompatible may switch the type with an explanatory note.

- [Control data and calculations](https://simpleasyty.com/simple-db/docs/chart-data/)

- [Choose and map a chart type](https://simpleasyty.com/simple-db/docs/chart-types/)

## Make the question precise

The suggestions run from the loaded result and its column types in the chart editor. They do not write SQL or ask an external AI service to analyze the records. They cannot establish the business meaning of a numeric column.

Check that an amount should be summed, a rating averaged and an identifier counted rather than added. SQL joins can duplicate records: Count of rows then counts the joined rows. Use Count distinct on the entity identifier, or prepare the correct grain in SQL, when the question is about unique orders or customers.

## If there is no useful suggestion

Confirm that the query returned rows and that dates and numbers have appropriate result types. Return real dates and numeric values; do not turn an amount into a currency string in SQL. Include a repeated category or a date where relevant, and avoid selecting only identifiers or text.

You can still configure Data and Chart manually. Reduce excessive categories, choose a coarser date period or summarize in SQL for a very large result. Suggestions operate within the same result and chart limits as the editor.

- [Try the worked examples](https://simpleasyty.com/simple-db/docs/chart-examples/)
