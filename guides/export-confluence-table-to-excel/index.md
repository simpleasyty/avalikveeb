---
url: https://simpleasyty.com/guides/export-confluence-table-to-excel/
language: en
---

Simple Tables

# How to export a Confluence table to Excel

Simple Tables can expose download controls so readers can take the rendered table data into CSV or Excel-compatible workflows.

Build a workflow  10 min to try

## What you will build

An XLSX or CSV export whose row and column scope you have checked against the published table.

## Before you start

- Simple Tables installed on your Confluence site and permission to edit the example page.

- A small representative dataset. Use the same Task, Team, Status, Hours and Due headers throughout the exercise.

## Worked example

Four tasks you can use to reproduce the result

```
Task,Team,Status,Hours,Due
Alpha,Platform,Open,8,2027-01-15
Beta,Platform,Done,5,2027-02-01
Gamma,Support,Open,3,2027-01-20
Delta,Support,Done,0,2027-02-05
```

1

## Enable table downloads

Edit the Simple Table, open display settings, enable the download action, choose the supported format options, and publish the page.

- 1Open table settings

- 2Enable download

- 3Publish

- 4Test the file as a page viewer

2

## Check exported values

Confirm how calculated columns, formatted numbers, hidden columns, and filtered rows should appear. Use the documentation and a representative sample before relying on the export for downstream processing.

3

## Choose CSV or Excel

CSV is portable and easy to process. Excel is more convenient for users who want to continue working in a spreadsheet application. Choose based on the next step rather than visual appearance alone.

## Check your result

- Enable downloads, filter Status to Open and download XLSX: expect Alpha and Gamma.

- Hide Due from the visible table and verify that it is absent from the export's visible-column selection.

- Compare values, column headers and row counts in the file. The export contains values, not the original workbook's formulas or styling.

## If something does not look right

### Only a subset of records is exported

Clear active filters when you need the full resolved table. Downloads use filtered rows across the result, rather than only the current page.

### CSV opens with unexpected columns

Check the spreadsheet application's delimiter handling and test text containing commas or line breaks. Use XLSX when that provides the clearest transfer for your data.

## Continue with the documentation

- [Download CSV or Excel](https://simpleasyty.com/simple-tables/docs/download-csv-excel/)

- [Calculated columns](https://simpleasyty.com/simple-tables/docs/calculated-column/)

## Questions about this workflow

**Can page viewers download a Simple Table?** 

Yes, when the download control is enabled in the table configuration.

**Do calculated columns appear in exports?** 

Calculated columns operate on table values and are included according to the documented export behavior. Test the target workflow with representative data.
