---
url: https://simpleasyty.com/simple-db/docs/table-results/
language: en
---

PAGE MACROS & VIEWS

# Configure a table view

Search, filter, group, format and edit SQL results with familiar table controls.

## Choose reader search and filter controls

In Display, use Search & Filter bar to choose which controls readers can use. These four options are shared by table and card views from Simple DB 4.6.0.

| Option in the app | Reader controls |
| --- | --- |
| Search & filter | Readers can switch between text search and structured filters. |
| Search only | Text search is available without the filter editor. |
| Filter only | Structured filters are available without text search. |
| Hidden | The bar is hidden from readers. |

## Save the initial mode and conditions

With Search & filter selected, Default view chooses whether the view opens in Search or Filter mode. Set the search text or filter conditions in the preview, apply the settings and save the view on its source or in the macro.

Filters support typed conditions, AND/OR groups and relative dates. When Default view is Filter and saved conditions exist, Hide for readers keeps those conditions applied without displaying the bar. Hiding controls or fields does not restrict access to the loaded data.

## Filter the loaded result

Search and filters apply to the rows already loaded by SQL, across the result pages. They do not search the whole database or fetch additional rows. In a published macro, reader changes remain local and do not overwrite saved defaults. Change SQL or its parameters to load a different set of records.

## Columns and value formats

Drag columns into order, rename headings and choose which columns are visible. Set text, number, date, boolean or enum types. Numbers support currency, percent, precision and progress bars; dates support locale, ISO or custom formats. Confluence user, page and space references use Atlassian-aware fields.

## Grouping and summaries

Group by one or more columns. Groups show record counts and numeric summaries: sum, average, minimum and maximum. Grouping turns off row editing.

## Reader controls and CSV

Configure sorting, row numbers, refresh and page size. Pagination and filters operate on loaded results. Export CSV uses the filtered rows, visible columns, headings and formats; it is not a full database export.

## Edit eligible rows

Use inline or form editing, insert and delete only when the source resolves to a writable physical table with a primary key and the viewer has permission. Changing the display type does not grant write access.

## Reuse result views

Create result views with their own layouts and settings. Pin a view to a saved source when you have write access; draft views stay local to Studio. Macros can copy a source preset; later preset changes do not automatically update existing macros.

## Configure every table-view control

The full result-view guide covers the read-only preview, Name, Description, Visualization and Display/Columns/conditional Editing tabs. Save a draft on the query or table after Apply to persist it. Search & Filter, Sorting, Grouping, Row numbering, Page size, optional Refresh and CSV are independent display controls. Hidden controls and columns are not access restrictions.

Click an existing filter condition to edit it. A colored marker in the column header identifies an active filter. In a published macro, search and filter changes apply locally to loaded rows without reloading the full macro or changing its saved defaults. Change the SQL source or parameters when you need different database rows.
