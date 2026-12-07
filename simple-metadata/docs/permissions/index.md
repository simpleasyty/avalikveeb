---
url: https://simpleasyty.com/simple-metadata/docs/permissions/
language: en
---

MANAGE SCHEMAS

# Schema permissions

Control where schemas can be used and who can fill them in.

## Eligibility

A schema can be restricted by Confluence spaces, page labels and groups. The capture and report macro only offer schemas that are eligible for the host page and current user.

## Plan access before publishing

Use the schema permissions editor to keep sensitive schemas out of unrelated spaces. Test the macro with an intended author before rolling it out broadly.

## Recover from a temporary Confluence failure

Simple Metadata retries some temporary Confluence failures a limited number of times while loading pages and checking access. If Confluence remains unavailable, the app explains that Confluence could not complete the request instead of presenting it as a permission denial.

Use Try again when it appears during administration or initial macro loading. If a loaded report cannot retrieve its rows, use Refresh report. Access is checked again before protected content is displayed. Saves are not retried automatically; check whether your changes were saved before submitting them again.

## Public pages and schema restrictions

Public macro viewing does not enable anonymous access for a Confluence site or space. Configure public access in Confluence first, then publish the macro configuration. Both the host page and report source pages are checked for public readability on each request.

Schema space and page-label restrictions still apply. Anonymous and guest viewers cannot satisfy schema group restrictions on the public path. Public readers receive no access to schema discovery, administration, metadata writes or retained history. Test the published page while signed out before sharing it.

## How eligibility is evaluated

A schema can be limited by Confluence space, page label and group membership. The capture and report settings query only schemas that are eligible for the host page and current person, so restrictions apply before an author selects a schema.

Rules combine as safeguards: use the smallest scope that matches the workflow, then test both the intended page and an intended author or reviewer before publishing broadly.

## Plan for moved pages

Eligibility depends on the current page context. If a page changes space or labels, recheck whether the schema should remain available there and whether reports should still include the page's metadata.
