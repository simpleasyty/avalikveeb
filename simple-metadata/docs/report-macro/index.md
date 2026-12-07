---
url: https://simpleasyty.com/simple-metadata/docs/report-macro/
language: en
---

CREATE REPORTS

# Build a Metadata Report

Build Confluence reports with metadata, page status, owner, contributors, labels, dates and version. Configure columns and indexed filters.

## Configure columns

Insert Metadata Report, choose an eligible schema and select the fields to display. The report enriches page, space and entity values for readable table cells.

## Fixed and exposed filters

Fixed filters constrain the report configuration. Exposed filters let viewers refine results with typed controls, but only indexed schema fields are available.

## Choose viewer controls and formatting

Enable search and filters, sorting, grouping, full screen, or CSV download for the published report. Choose comfortable or compact density and set header, row, border and group-row colors to fit the page.

## Loading results

Reports load metadata incrementally. A report request can return up to 500 metadata records; use deliberate indexed filters to keep a large result set useful.

## Recover from a temporary Confluence failure

Simple Metadata retries some temporary Confluence failures a limited number of times while loading pages and checking access. If Confluence remains unavailable, the app explains that Confluence could not complete the request instead of presenting it as a permission denial.

Use Try again when it appears during administration or initial macro loading. If a loaded report cannot retrieve its rows, use Refresh report. Access is checked again before protected content is displayed. Saves are not retried automatically; check whether your changes were saved before submitting them again.

## Add Confluence system fields

Edit the Metadata Report macro and open Add columns in the column editor. Under System fields, select the page context you need, add the columns, review the preview and save the macro. Publish the page to apply the change. Existing reports keep their saved columns until you add more.

The catalog includes Page status, Page owner, Date created, Contributors and Labels, plus Page creator, Last editor, Last page modified, Lifecycle and Version. Together with the five existing columns, fifteen system fields are available. They are read-only Confluence context and do not require extra schema fields.

## Page ownership and contributors

These people columns describe different roles. Changing the owner does not change the original creator or the authors of page versions.

- Page owner: the person currently responsible for the page.

- Page creator: the original author who created the page.

- Last editor: the author of the latest Confluence page version.

- Contributors: distinct authors from the retrieved page versions, rather than page viewers or commenters. Long version histories can omit older contributors because retrieval is bounded.

## Editorial status, lifecycle and labels

Page status and Lifecycle answer different questions: an editorial state such as In progress is separate from whether the page is current or archived.

- Page status: the page's editorial content state, shown with its Confluence color. An unset state displays an em dash.

- Lifecycle: the publication state, such as Current or Archived.

- Labels: the page's labels, displayed as read-only chips.

## Page dates and version

Saving metadata and editing Confluence page content are separate events. Choose the timestamp that matches your report.

- Date created: when the Confluence page was created.

- Last page modified: the timestamp of the latest Confluence page version.

- Last modified: when the metadata document was saved; this existing column is not the page modification date.

- Version: the latest Confluence page version number.

## Identify the source page

The existing page and space columns remain available alongside the new fields.

- Page title: the source page's title.

- Space: the source space's name.

- Page ID: the source page's identifier.

- Space ID: the source space's identifier.

## Context availability and filters

Signed-in report views and settings previews retrieve current Confluence context for enabled columns under the viewer's access. Reload to see later page changes. Missing or unavailable context displays an em dash; a failed lookup does not prove that a page has no labels or contributors.

These columns do not create indexed schema fields. Fixed and exposed metadata filters still use indexed schema fields. To select source pages by space or label, use Pages included in this report in the Schema tab.

Anonymous and guest reports keep the existing public-only behavior: they return enabled metadata data columns without this signed-in Confluence context enrichment. The report does not grant access to private source pages.

## Readable imported statuses

Status values imported from Confluence Page Properties use the Confluence palette in Metadata Reports, including green, yellow, blue and red. The same mapping applies to existing schemas that saved native color names. Explicitly configured hex colors stay unchanged, and labels remain legible on light and yellow backgrounds.

## Publish a report for anonymous readers

The report page and every source page must already be anonymously readable in Confluence. The public report keeps the saved page scope and fixed filters, excludes private source pages, and returns only enabled data columns. Making the report page public does not publish its private sources.

Readers can use search, sorting, grouping, exposed filters, fullscreen and CSV when enabled in the published report. These controls apply to loaded rows; use Load more for additional results. Ask Rovo is unavailable in the public view. Guests use this same public path and need anonymously readable pages.

## Arrange and format columns

In the report column editor, drag columns to change their order, rename headings, and disable columns that readers should not see. Add schema fields or page context as needed.

Open a column to set text effects, alignment, direction, width and optional header or cell colors. Report formatting also offers comfortable or compact density and colors for headers, alternating rows, borders and groups.

## Analyze with Rovo

When Rovo is available on your site, enable Ask Rovo (AI analysis) in the report display settings. Save the macro and view the published page, then choose Ask Rovo to ask questions about the report. Analysis uses enabled columns and currently filtered, loaded rows; large reports may be truncated.

## Load more results

Use Load more to include additional results. Search, sorting, grouping, CSV export and Rovo analysis apply to the loaded rows.

## Build the report shape

Select an eligible schema, then add the schema fields and system context that readers need. Page title, space and last modified help people locate the source page; columns can be enabled, renamed, ordered and formatted for the report.

The macro is a site-wide view of saved metadata for its schema. It is not an editing surface: report interactions refine what a viewer sees without changing the schema or source documents.

## Configure viewer controls

Enable the filter bar to expose search and filter interaction, sorting for table headings, and grouping when readers need collapsible sections. Full screen gives wide reports room; CSV downloads export the rows currently displayed after the active search or filters.

Use fixed filters to constrain the published report. Exposed typed filters are based on indexed fields, so configure indexing before relying on a filter for a review workflow.

## Make dense data readable

Choose comfortable or compact density, then set a restrained palette for headers, odd rows, alternating rows, borders and grouping rows. Prefer concise enabled columns and focused filters because a single report request returns at most 500 metadata records.
