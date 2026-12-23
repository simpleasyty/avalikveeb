---
url: https://simpleasyty.com/guides/build-project-portfolio-with-metadata/
language: en
---

Simple Metadata

# Build a project portfolio from Confluence page metadata

A portfolio works best when each project team maintains its own page and every page answers the same questions. Use Simple Metadata to agree on the fields once, capture values beside the project content and assemble a report without copying those values into a central table.

Get started  30 min to try

## What you will build

Three project pages feed one report. Selecting Open returns Alpha and Gamma while each team's page remains the place to maintain its metadata.

## Before you start

- Simple Metadata installed, access to its global page and permission to create a schema.

- Three editable Confluence pages and a reader account for checking the published report.

## Worked example

Values to enter on three project pages

```
Page    status   team       budget
Alpha   Open     Platform   1200
Beta    Done     Platform    800
Gamma   Open     Support     400
```

1

## Agree on the record and fields

Treat one project page as one project record. Use the existing page title for its name. Define status as a Choice with Open and Done, team as Text or Choice, and budget as Number. Keep these meanings consistent rather than creating a different schema for every project.

2

## Create the project schema

Open Apps → Simple Metadata → Schemas and create a schema from scratch. Add the three fields, make status required and index the fields readers will filter, such as status and team. Review the schema's page and user restrictions before creating it.

3

## Capture values where the work lives

Edit Alpha, insert the Simple Metadata macro and choose the project schema. Save the macro and publish the page, then use its capture form to enter the example values. Repeat on Beta and Gamma with the same schema; a second macro for the same page and schema is not a second project record.

4

## Build a report page

Insert the Simple Metadata Report macro on a separate page. Choose the project schema and add the project fields plus the page title. Configure an exposed status filter so readers can choose Open or Done. Fixed filters constrain the report independently of reader choices; leave them empty for this complete sample.

5

## Publish and check the audience

Save the macro, publish the page and test status Open. Clear the exposed filter to recover the complete authorized set. If more results are available, use Load more before treating the visible rows as the whole portfolio. Check with the intended reader: a report does not grant access to restricted project pages.

6

## Maintain the schema and records separately

Update a project's values through its capture form. Change the shared schema only when the data definition changes, reviewing reconciliation work for existing records. Treat the metadata status as its own field; Confluence page status and page owner are separate system context.

## Check your result

- The unfiltered sample contains Alpha, Beta and Gamma; Open contains Alpha and Gamma.

- Change Alpha's budget through capture and refresh the report to verify the new value.

- A reader without access to a source page must not gain it through the report.

## If something does not look right

### The schema is missing from capture

Check the schema's space, label and group restrictions for that page and user, plus Confluence edit permission.

### Status cannot be exposed as a filter

Index status in the schema and complete any required reconciliation or index maintenance before testing again.

## Continue with the documentation

- [Create a schema](https://simpleasyty.com/simple-metadata/docs/create-schema-scratch/)

- [Capture on a page](https://simpleasyty.com/simple-metadata/docs/capture-macro/)

- [Fixed and exposed filters](https://simpleasyty.com/simple-metadata/docs/report-filters/)

- [Schema permissions](https://simpleasyty.com/simple-metadata/docs/permissions/)

## Questions about this workflow

**Can I copy a report to give someone access?** 

No. A normal report evaluates access to its source pages and schema. Grant the appropriate source access through the normal permission workflow.
