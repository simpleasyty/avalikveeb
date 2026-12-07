---
url: https://simpleasyty.com/simple-db/docs/macros/
language: en
---

PAGE MACROS & VIEWS

# Add Simple DB macros to Confluence

Embed a query result or a live scalar value in a Confluence page.

## Manage reusable custom views

In the macro editor, choose a default or custom view. Use New view to save the current layout with a view name and description. Edit a custom view to update it or delete it after confirmation. Saving a source view requires write access and is separate from saving the macro.

## Simple DB macro

Insert the Simple DB macro to display a table, view or saved query. Choose the source and configure a table, cards or metrics presentation. The macro runs its source for the current viewer when the page is rendered.

## Simple DB value macro

Insert Simple DB value in a sentence to display a scalar value from a query or table. Configure the source and value, then publish the page. This inline macro is intended for a single value rather than a full result set.

## Keep embedded content connected

Macros refer to objects in the current Simple DB installation. If an object is removed, edit the macro and select a replacement source. The presentation settings are retained when possible.

## Share presentations deliberately

A SQL view defines a database query; a result view defines how results are presented. Save reusable presets on their source, then choose the presentation in the macro editor and save the macro separately. Normal reader authorization and explicitly opted-in anonymous reading are different access modes; consult the public-page guide before publishing selected data.
