---
url: https://simpleasyty.com/guides/migrate-page-properties-to-metadata/
language: en
---

Simple Metadata

# Migrate Page Properties into structured metadata

A Page Properties estate often contains slightly different labels and values that look identical in a report. Start with one report and a small set of known pages. Simple Metadata can import the records into a schema while preserving the original Confluence content for comparison.

Go further  30 min to try

## What you will build

A reviewed schema and imported records for a pilot report, with a verified Metadata Report and a clear cutover plan.

## Before you start

- Access to Simple Metadata administration and read permission on the source pages.

- An existing Page Properties Report, or a known space and label. Adding capture macros also requires page-update permission.

## Worked example

A small import campaign you can audit

```
Source report: Project portfolio
Spaces: PROJECTS
Label: project-record
Properties: Status, Team, Budget
Pilot pages: Alpha, Beta, Gamma
```

1

## Inventory the pilot report

Record its spaces, labels, Page Properties block selection and a few representative pages. Compare Status, Team and Budget on those pages before importing. Note empty values, repeated property names and numeric-looking identifiers; inference cannot decide your business meaning.

2

## Open the import workflow

From Schemas, choose Import and select Page Properties. Discover the source report and review its scope. If there is no suitable report, use the space-and-label path. Keep the pilot narrow enough that you can manually explain every included page.

3

## Review the inferred schema

Inspect the preview's sample pages and field mapping. Set Budget to Number only when the source values really are quantities, choose consistent status values and index the fields needed by filters. The preview is a sample used for inference; the import walks the matching campaign, not just the visible preview rows.

4

## Choose capture placement deliberately

Review the confirmation and decide whether to place capture macros on imported pages. That option needs update permission in addition to read access. Each selected campaign creates its own schema, so overlapping campaigns can represent a page separately; do not select duplicate reports expecting automatic deduplication into one schema.

5

## Follow the background job

Start the import and inspect progress in Processes. Review skipped pages and failures rather than equating a search total with imported records. A capture-placement error can occur after metadata was imported successfully; inspect that stage before repeating the entire campaign.

6

## Validate before switching reports

Create a Simple Metadata Report using the imported schema and compare the pilot page names and values with the originals. Test a capture edit and a report filter. The import leaves the Page Properties content in place: agree where future edits belong and move readers only after the comparison passes.

## Check your result

- The campaign's source scope matches the report you selected.

- Every included pilot page has the expected Status, Team and Budget values.

- A read-only source can be imported without assuming its capture macro was placed; verify that separately.

## If something does not look right

### The preview and imported counts differ

Preview is sampled; the job walks the campaign. Check permissions, matching rules, skipped records and job diagnostics before attributing the difference to lost data.

### Imported metadata exists but a page has no capture macro

Check whether placement was selected and whether the initiator can update that page. Review placement failures in Processes.

## Continue with the documentation

- [Page Properties import](https://simpleasyty.com/simple-metadata/docs/page-properties/)

- [Review inferred types](https://simpleasyty.com/simple-metadata/docs/field-types/)

- [Build the replacement report](https://simpleasyty.com/simple-metadata/docs/report-macro/)

- [Permissions](https://simpleasyty.com/simple-metadata/docs/permissions/)

## Questions about this workflow

**Does import remove the original Page Properties macros?** 

No. Original Page Properties and report macros remain. Plan the reporting and editing cutover separately after validating the imported records.
