---
url: https://simpleasyty.com/guides/design-validated-metadata-schema/
language: en
---

Simple Metadata

# Design a metadata schema that catches inconsistent data

Reliable reports start with data people can enter consistently. This workflow builds a small request schema and checks both valid and invalid examples before other teams depend on it. It also separates validation, indexing and permissions, which solve different problems.

Build a workflow  25 min to try

## What you will build

A request form that requires an identifier and status, rejects a negative effort value and exposes only deliberately indexed fields to report filters.

## Before you start

- Permission to create and manage a Simple Metadata schema.

- An editable test page and a short list of the questions your future report must answer.

## Worked example

A valid document to enter through the capture form

```
{
  "request_id": "REQ-001",
  "status": "Open",
  "effort": 8,
  "review_date": "2027-01-15"
}
```

1

## Define one record

Decide that a page represents one request. Keep the request identifier as Text so REQ-001 stays an identifier. Use Choice for status, Number for effort and Date for review_date. Repeated items belong in a List only when they genuinely form part of the same record.

2

## Set required fields and constraints

Create the schema from scratch. Require request_id and status, define Open, Review and Closed as the allowed statuses, and set effort's minimum to zero. Use a date format for review_date. Add concise field descriptions so authors understand what to supply without reading the full schema.

3

## Choose the fields to index

Index status and review_date if reports need status selection and review-date ranges. An indexed field is available for query filtering; it is not automatically required or private. Keep large free-text descriptions out of the index unless there is a specific query need.

4

## Test a valid capture

Add the Simple Metadata macro to the test page and select this schema. Enter the sample, save it and reopen the form. Confirm that the identifier, zero-capable numeric field and calendar date retain their meanings. Use the real capture form rather than assuming a schema preview proves that saving works.

5

## Try the mistakes you want to prevent

Clear the required status and try a negative effort. Check the form's validation messages, then restore valid values and save. Test a blank optional review date separately: optional does not mean every nonempty value is valid. Confirm that the report exposes the indexed fields you chose.

6

## Roll out a definition you can maintain

Review schema permissions for the intended pages and people, then reuse the schema across request pages. When requirements change, inspect the impact on existing metadata and follow reconciliation in Processes. Keep field identity stable when changing labels; do not casually replace fields already used by reports.

## Check your result

- The sample saves and reopens without losing its identifier or date.

- Missing status and negative effort are caught; a valid zero effort is accepted.

- Report filters offer the indexed fields, and a user outside the schema's eligible context cannot use it.

## If something does not look right

### Old metadata does not satisfy the updated schema

Review the schema-change impact and reconciliation state. Inspect affected records and repair their values deliberately before relying on a filtered report.

### A valid-looking date fails validation

Check whether the field expects Date, Date and time or another format. Use a calendar date such as 2027-01-15 for this exercise.

## Continue with the documentation

- [Field types](https://simpleasyty.com/simple-metadata/docs/field-types/)

- [Indexing](https://simpleasyty.com/simple-metadata/docs/indexing-and-filters/)

- [Validate and repair metadata](https://simpleasyty.com/simple-metadata/docs/capture-entry/)

- [Schema reconciliation](https://simpleasyty.com/simple-metadata/docs/reconciliation/)

## Questions about this workflow

**Does marking a field indexed make it mandatory?** 

No. Indexing makes supported report filtering possible. Required fields, validation rules and access permissions are configured separately.
