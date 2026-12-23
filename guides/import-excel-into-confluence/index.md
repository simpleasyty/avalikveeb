---
url: https://simpleasyty.com/guides/import-excel-into-confluence/
language: en
---

Simple Tables

# How to import Excel into Confluence

Simple Tables reads XLS and XLSX files in the browser and turns the selected sheet into a configurable table on the Confluence page.

Get started  15 min to try

## What you will build

A four-record Excel sheet published as an interactive table, with a repeatable check before each refresh.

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

## Prepare the workbook

Use a clear header row, keep each column consistent, and remove decorative rows that are not part of the dataset. Date and number formatting should represent the values users expect to sort and calculate.

2

## Import the file

Insert the Simple Table macro, choose an imported-data source, upload or select the workbook, choose the relevant sheet when prompted, and review the generated preview.

- 1Insert Simple Table

- 2Select or upload XLS/XLSX

- 3Review detected headings and data types

- 4Configure table controls

- 5Publish the page

3

## Validate before publishing

Check date columns, zero values, formulas represented as values, and empty cells. Then test sorting and calculations in the preview.

## Check your result

- Create a sheet from the example below, save it as XLSX and confirm four rows after import.

- Hours totals 16; Delta remains numeric zero and Due sorts as a date.

- Confirm which worksheet was imported. Change the workbook, re-import through the macro and verify the source count again.

## If something does not look right

### Extra title or total rows appear

Prepare a clean rectangular dataset with one header row. Remove decorative headings and source subtotal rows before importing.

### The published table does not follow workbook edits

An uploaded file is an imported snapshot. Replace or re-import that source deliberately; do not assume an automatic Excel synchronization.

## Continue with the documentation

- [Upload files](https://simpleasyty.com/simple-tables/docs/file-upload/)

- [Column data types](https://simpleasyty.com/simple-tables/docs/data-type-column/)

- [Calculated columns](https://simpleasyty.com/simple-tables/docs/calculated-column/)

## Questions about this workflow

**Does Simple Tables support both XLS and XLSX?** 

Yes. Both formats are documented as supported Excel sources.

**Is the workbook sent to an external conversion server?** 

The documented Simple Tables workflow parses files client-side within the Forge app rather than using an external file-processing service.
