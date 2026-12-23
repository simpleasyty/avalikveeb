---
url: https://simpleasyty.com/simple-db/docs/result-views/
language: en
---

PAGE MACROS & VIEWS

# Create and administer reusable result views

Configure the preview, display controls and columns, then save useful presentations on a table or query.

## One source, several useful presentations

A result view is a named presentation of query results, not a CREATE VIEW statement or a copy of rows. For example, keep a detailed operational table and a summarized management presentation on the same source. Give each view a name and optional description so readers can choose the right one.

## Configure with a read-only preview

Run a query to obtain results, then use New view or the settings control on a result-view tab. The dialog previews actual loaded rows while you change Name, Description and Visualization. The preview is read-only. Table, Chart, Cards and Metrics are available for suitable read results without separate visualization feature switches. Chart uses its own Suggested, Data, Chart and Style controls with a live data table.

## Display: choose reader controls

For a table view, Display controls Search & Filter bar, initial Search or Filter mode, saved filter conditions, Hide for readers, Sorting, Grouping, Row numbering and Page size. Viewer actions configure Refresh where offered and Download as CSV. Grouping turns off editing. Search, filters and paging operate on loaded results, not on all database rows.

## Columns: choose what people see

Use Columns to reorder fields, change displayed headers, set Visible/Hidden and configure field types and formats. The Data field remains the SQL result column. A friendly header or currency format changes presentation, not the SQL schema. Hidden columns and hidden filter controls are not access restrictions.

## Editing: only for writable results

When the source and primary-key lineage permit CRUD, an Editing tab offers Edit rows and Insert rows modes Off, Inline or Form, plus Allow delete. Cards support inline/form editing and form insertion. Grouping and table editing are mutually exclusive. These controls never grant access: each write still needs the viewer’s source permissions. Aggregated results such as counts by deal stage are read-only.

## Apply, save and manage defaults

Apply updates the current view; it does not by itself persist a draft on the source object. Use the save control on the view tab to keep that view and its settings on the query or table. Removing its saved version keeps a local draft. Saving source views requires Write, separately from saving a macro.

Under Properties → Result views, review saved names, descriptions and visualization types. With Write, reorder entries, Set as default and remove saved recommendations. The default opens first. Object Admin manages Restrictions and schema; it is not a substitute for publishing or saving the presentation.

## Reuse on pages

Choose the saved source and available result view in the macro editor, review parameter bindings and save the macro. The same source can serve different pages without duplicating rows. Reader filtering adjusts the loaded view; SQL WHERE, ORDER BY and LIMIT determine which records are retrieved.

## Manage shared views from the macro editor

With Write access to the selected source, New view saves the current layout as a reusable source view. Edit an existing saved view to change its name, description or visualization, or delete it with confirmation. These changes affect the shared source presets independently of saving the macro. Review other pages that use the same view before changing it.
