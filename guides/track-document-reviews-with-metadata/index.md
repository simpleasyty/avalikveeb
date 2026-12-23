---
url: https://simpleasyty.com/guides/track-document-reviews-with-metadata/
language: en
---

Simple Metadata

# Create a document review register in Confluence

A review register should tell a reviewer what needs attention and link back to the document. Use explicit metadata fields for the review process rather than treating a page's last-modified date as proof that its content has been reviewed.

Build a workflow  25 min to try

## What you will build

A review register where a fixed cutoff and status filters produce an explainable queue, with each record linked to its document page.

## Before you start

- Simple Metadata and permission to create a schema and edit three test documents.

- An agreed meaning for Draft, Review and Approved, plus an explicit review cutoff for the exercise.

## Worked example

Three document records; use 2027-01-31 as the cutoff

```
Page             status     reviewer   review_date
Security policy  Approved   Maya       2027-01-15
Access policy    Review     Noah       2027-01-10
Backup policy    Draft      Maya       2027-03-01
```

1

## Define the review policy

Agree who records a review, what Approved means and whether review_date is the next required review. This exercise uses the next review date. A metadata status is a declared process value; it does not itself implement approvals, send reminders or change Confluence permissions.

2

## Create the register schema

Add status as a required Choice, reviewer as a Confluence user reference and review_date as Date. Index status and review_date, plus reviewer if reports need reviewer selection. Explain the date's meaning in its field description and review the schema's space and user restrictions.

3

## Capture a record on each document

Insert the Simple Metadata macro on the three test pages and use the same schema. Enter the example values through the form, choosing actual test users for Maya and Noah. Publish page changes and reopen capture to verify the saved records.

4

## Build the review queue

Insert a Simple Metadata Report and include page title, status, reviewer and review_date. Set a fixed review_date condition on or before 2027-01-31. Expose status so readers can narrow the date-bounded queue without changing the configured cutoff.

5

## Check process values against page context

The date-bounded sample contains Security policy and Access policy. Selecting Review leaves Access policy. Confluence page owner and last-modified are useful optional system columns, but they describe page context rather than replacing your reviewer or next-review fields.

6

## Record the next review and inspect history

After performing a review, update the metadata deliberately and set the next review date. Refresh the report and confirm that the record leaves the old cutoff. Use Metadata history to inspect saved metadata changes; page-content versions and metadata revisions are separate histories.

## Check your result

- The cutoff includes two documents, and status Review narrows the sample to Access policy.

- Moving Access policy's review_date to 2027-03-01 removes it from the date-bounded queue.

- The assigned reviewer can open the linked page and the record history through the permitted surfaces.

## If something does not look right

### A reviewed document still appears

Check the saved next-review date and report's fixed cutoff, then refresh. Changing only Confluence page status does not update the metadata status.

### Nobody receives a reminder

This workflow creates a review queue. Assign an operational review routine or a separately configured notification process rather than assuming the report schedules messages.

## Continue with the documentation

- [Confluence references](https://simpleasyty.com/simple-metadata/docs/field-confluence-reference/)

- [Report filters](https://simpleasyty.com/simple-metadata/docs/report-filters/)

- [Metadata history](https://simpleasyty.com/simple-metadata/docs/entries-and-history/)

- [Report system fields](https://simpleasyty.com/simple-metadata/docs/report-macro/)

## Questions about this workflow

**Does editing a document mark its review complete?** 

No. Last modified is page context. This workflow records an explicit review status and next-review date in metadata.
