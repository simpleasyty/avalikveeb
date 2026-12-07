---
url: https://simpleasyty.com/simple-tables/docs/enum-columns/
language: en
---

CONFIGURE COLUMNS

# Enum columns

Use Enum for recurring categories such as status, priority or team. Choose how values look and assign their colors in Enum configuration.

See it in action

Public demo in English · No sign-in required

[Try the live example](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133890121)[All demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Choose Enum

Choose Enum for recurring values such as status or priority, then set their appearance and colors.

- 1

Edit the Simple Table macro and open Columns.

- 2

Select a column and choose Enum under Display → Data type.

- 3

Open Enum configuration to choose Appearance and review discovered values.

## Appearance options

Appearance controls how each category value looks in the table. Assigned colors remain in place when you switch between these styles.

### Pills

Colored lozenges. This is the default.

### Status

Outlined statuses in the Confluence style.

### Colored text

Text shown in the value’s assigned color.

### Simple

A small colored circle beside the text.

### Raw

Plain text without category styling.

## Discovered values and colors

The editor reads the different values already present in the column and previews them using your chosen appearance.

Enum backgrounds use the same Atlassian palette as table and column backgrounds: 36 colors in four rows of nine, with Default for white below. Automatic assignments use these colors from dark to light. Explicitly saved colors are preserved.

| What you do or see | What happens |
| --- | --- |
| A value appears in the list | It receives an automatic color. You can see that color beside the value. |
| Choose a different color | The new color is saved for that value and used wherever the same value appears. |
| Remove a chosen color | The value stays in the table and returns to its automatic color. |
| More than 25 different values | The editor shows a warning because so many categories may be hard to distinguish. |
| More than 50 different values | Only the first 50 appear in the editor list. The other values remain in the table. |

## Add a custom value

Use Add custom value to enter a label and choose its color, even if the value is not yet present in the data. Custom values can be edited or removed later. This defines how a matching value will look; it does not add a row to the table.

RELATED RECOMMENDATIONS

## Continue with categories

See column colors and filters for other ways to work with repeated values.

[**Learn more about this setting.** Learn more](https://simpleasyty.com/simple-tables/docs/column-colors/)[**Filters** Refine which rows are included in the view.](https://simpleasyty.com/simple-tables/docs/filters/)
