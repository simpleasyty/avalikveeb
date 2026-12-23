---
url: https://simpleasyty.com/guides/import-csv-into-confluence/
language: en
---

Simple Tables

# How to import CSV into Confluence

CSV is a practical source when another system can export rows and columns but does not need to stay connected live to Confluence.

Get started  10 min to try

## What you will build

A clean imported task table with predictable types and a clear process for replacing its source.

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

## Check the CSV

Confirm the delimiter, header row, text encoding, and quoting around values that contain commas or line breaks. Consistent column values improve automatic type detection.

2

## Create the table

Insert Simple Table, paste CSV content or upload/select the file, review the preview, configure columns and display controls, and publish.

- 1Paste or select the CSV

- 2Review headings

- 3Confirm number and date columns

- 4Enable the required viewer controls

- 5Publish

3

## Update the data

When the source changes, edit the macro and replace or edit the imported data. Verify calculated columns and grouping after any structural change to the CSV.

## Check your result

- Paste the exact example and confirm five columns and four data rows.

- Keep Hours numeric, Due a date and task names as text. Confirm Hours totals 16.

- After replacing the CSV, review column mappings, calculations and saved conditions before publishing.

## If something does not look right

### A quoted value creates an extra column

Check the delimiter and quoting in the original file. Review a small representative sample including embedded commas and line breaks before importing the full file.

### An identifier loses leading zeros

Keep the identifier as Text. A number type is suitable for quantities, not every sequence of digits.

## Continue with the documentation

- [Paste CSV or JSON](https://simpleasyty.com/simple-tables/docs/paste/)

- [Upload files](https://simpleasyty.com/simple-tables/docs/file-upload/)

- [Search](https://simpleasyty.com/simple-tables/docs/search-bar/)

## Questions about this workflow

**Can I paste CSV instead of uploading a file?** 

Yes. Simple Tables supports pasted CSV and JSON content.

**What happens when a CSV column mixes numbers and text?** 

Type detection uses the observed values. Review mixed columns in the preview and set the intended type explicitly when needed.
