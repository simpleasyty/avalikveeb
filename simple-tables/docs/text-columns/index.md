---
url: https://simpleasyty.com/simple-tables/docs/text-columns/
language: en
---

CONFIGURE COLUMNS

# Text columns

Choose Text for names, descriptions, IDs and values that should be read as words rather than numbers or dates.

See it in action

Public demo in English · No sign-in required

[Try the live example](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134479907)[All demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Choose Text as the data type

Choose Text for names, descriptions and IDs whose characters should stay exactly as entered.

- 1

Edit the Simple Table macro and open Columns.

- 2

Select the column and choose Text under Display → Data type.

- 3

Check the preview and save. An ID such as 00123 stays text, preserving its leading zeros.

## Text configuration: where links open

When Data type is Text, the Text configuration control appears below it. Open links in offers two choices:

### New tab

The default. Detected links open in a new browser tab.

### Same window

Detected links open in the current browser window.

## Which links are detected?

The cell can mix ordinary text and links. Simple Tables detects plain URLs, Markdown links and HTML anchors. It also recognizes mailto: and tel: addresses. Links using other protocols remain plain text.

## Examples

Plain URL

https://example.com

Markdown

[Project plan](https://example.com/plan)

HTML anchor

<a href="https://example.com/plan">Project plan</a>

Changing where a link opens affects navigation only. The text value stays available for search, filters and sorting.

RELATED RECOMMENDATIONS

## Other column settings

Text style, position, colors and visibility have their own guides.

[**Learn more about this setting.** Learn more](https://simpleasyty.com/simple-tables/docs/style-and-alignment/)[**Learn more about this setting.** Learn more](https://simpleasyty.com/simple-tables/docs/column-colors/)[**Hide columns** Keep the visible table focused on the intended context.](https://simpleasyty.com/simple-tables/docs/hide-column/)
