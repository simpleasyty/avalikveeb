---
url: https://simpleasyty.com/simple-db/docs/column-display/
language: en
---

PAGE MACROS & VIEWS

# Configure column display and field formats

Present text, numbers, dates, booleans, statuses and Atlassian references without changing SQL column types.

## Display settings are separate from the schema

Open a result view’s settings and choose Columns. Reorder fields, set a reader-facing Header, review the read-only Data field and toggle visibility. Preview the first row to check the result. These settings belong to the presentation; physical SQL columns are managed in Properties → Columns.

## Text, numbers and dates

Text supports single-line or multiline display and same-tab or new-tab links. Number formats include Plain, Decimal, Compact, Percent and Currency, with precision and an optional progress bar. Date fields support Date or Date & time and locale, ISO8601 or custom formatting. Formatting does not change the value stored in SQL.

## Boolean and enum/status fields

Boolean fields render supported true/false values. Enum values can use Pill, Status, Colored text, Simple or Raw appearances, with per-value colors. When values come from a physical SQL ENUM, its allowed options are schema-locked: recolor them in the view and change the SQL definition to change the allowed set.

## Atlassian references and access

The Confluence catalog can resolve user, page and space references when the corresponding resolver is available. Store values in the format that the selected field type expects and test with an intended reader. Rendering a reference does not grant access to its Confluence content. Hiding a field is not a data-access policy.

## Discover enum values and choose colors

Changing a column to Enum discovers distinct values from the loaded preview, up to 25 values. Existing configurations offer Use loaded values to merge missing options while preserving custom colors and descriptions. The color picker provides the same 36-color palette as Simple Tables. This does not scan unloaded database rows or change a SQL ENUM definition.
