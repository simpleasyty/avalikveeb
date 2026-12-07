---
url: https://simpleasyty.com/simple-metadata/docs/troubleshooting/
language: en
---

ADMINISTRATION & TROUBLESHOOTING

# Troubleshoot schemas, filters and reports

Resolve the most common eligibility, indexing and report-result problems.

## Before you begin

Check these requirements before following the steps below.

- The schema, page and report you are investigating.

## A schema is missing

Check the schema's space, page-label and group permissions against the host page and current user. Capture and report configuration only offer schemas eligible for that context.

## A filter is unavailable or empty

Confirm that the field is indexed. Metadata saved before indexing may need to be saved again or reconciled before the index contains values.

## A report is incomplete

A list or report request returns up to 500 metadata records. Narrow the result with deliberate indexed filters and keep the report's enabled columns focused.

## Confluence is temporarily unavailable

This message means that a Confluence API could not complete the request after limited automatic retries. It can affect both macros and the app’s administration screens, even when the rest of the Confluence page loads. It does not by itself confirm a general Atlassian outage.

Wait a moment and choose Try again in the app or during initial macro loading. Use Refresh report for a failed row request in an already loaded report. If the problem persists, contact support with the site URL, the exact message and the approximate time including the time zone.

A real permission denial still blocks access. Retrying a read does not grant permissions or repeat a save, and a sustained Confluence outage may continue to prevent metadata from loading.

## A guest can open the page but cannot see its metadata

A Confluence guest is signed in and may have access to a private page. Simple Metadata currently uses the public read-only path for guests, so guest access to metadata on private pages is not supported. The macro now explains this limitation explicitly.

This message does not mean that the guest invitation failed, and it does not change the page’s Confluence permissions. Existing public-page viewing still requires anonymous readability for the host page and each report source page, together with the schema’s applicable restrictions.
