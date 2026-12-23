---
url: https://simpleasyty.com/simple-db/docs/card-results/
language: en
---

PAGE MACROS & VIEWS

# Configure a card view

Present query rows as readable cards or a compact list on a Confluence page.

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

Cards use the same structured filter bar as tables. Search and filters can inspect result columns, including fields omitted from the card layout; hiding a field is not a data-access restriction. They apply across loaded result pages, return browsing to the first page and preserve each record’s identity for editing.

Reader changes in a published macro remain local. To load other database rows, change the SQL source or parameters rather than the client-side filter.

## Choose the card layout

Cards can use a grid or list layout. In a grid, choose the number of cards per row; choose comfortable or compact density and a bordered, elevated or plain appearance.

## Choose the card content

Select an optional title and subtitle column, then choose the fields to display and their order. Empty fields can be hidden so cards focus on values that are present.

## Make long results easier to browse

Card results are paginated. The page size depends on the chosen layout and number of cards per row. Use a filtered SQL query when the page should show only a specific subset of records.

## Editing

When the source supports row editing, cards can offer inline or form-based edits, deletion and form-based insertion according to the configured capabilities. Cards do not provide an inline draft row for insertion.

## Editing and field configuration

Where the source and permissions allow CRUD, configure Edit cards as Off, Inline or Form, Insert cards as Off or Form, and Allow delete. Cards do not provide an inline insertion row. Choose body field visibility and order separately from the reserved title/subtitle fields; field format settings use the same text, number, date, enum and Atlassian field types as table results.
