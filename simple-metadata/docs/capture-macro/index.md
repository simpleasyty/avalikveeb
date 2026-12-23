---
url: https://simpleasyty.com/simple-metadata/docs/capture-macro/
language: en
---

CAPTURE DATA ON PAGES

# Capture metadata on a page

Configure the Simple Metadata macro and collect structured values.

## Configure the macro

Insert Simple Metadata, select one eligible schema and optionally enable the on-page history timeline. Add another macro if a page needs a separate schema.

## Choose what readers see

Choose a normal, compact or card field layout. You can hide empty fields in page view, show the block only to page editors, or hide the block entirely while retaining its saved metadata for reports.

## Validate and repair

The generated form validates data against the schema. Existing metadata displays compliance state; the repair action applies best-effort fixes and highlights fields that still need review.

## Recover from a temporary Confluence failure

Simple Metadata retries some temporary Confluence failures a limited number of times while loading pages and checking access. If Confluence remains unavailable, the app explains that Confluence could not complete the request instead of presenting it as a permission denial.

Use Try again when it appears during administration or initial macro loading. If a loaded report cannot retrieve its rows, use Refresh report. Access is checked again before protected content is displayed. Saves are not retried automatically; check whether your changes were saved before submitting them again.

## Read metadata on public pages

When Confluence already permits anonymous access to a published page, visitors can read its Simple Metadata macro without signing in. The macro shows current metadata only; editing, adding metadata, repair and history remain unavailable in this public view. Guests use the same public read-only path, so guest access alone does not make a private page eligible.

Editors only and Hide macro keep capture macros hidden from public viewers. A hidden capture record may still appear through enabled columns in a public Metadata Report. Space and label restrictions still apply, and public viewers cannot satisfy schema group restrictions.

## Configure the page experience

Select one eligible schema for each capture macro. A page may use more than one macro when it needs separate records, but metadata for each page remains scoped to its page and selected schema.

Choose whether to show the schema heading, compliance state and history timeline. The history control lets readers inspect earlier saved versions; the compliance state signals whether the current document satisfies the schema.

## Display and access options

Normal layout gives fields more space, compact reduces vertical space, and cards separate fields visually. Hide empty fields when a reader-facing page should focus on completed data; editors still see the fields needed to complete the metadata.

Editors-only limits the rendered block to people who can edit the page. Hide macro removes the block from page view entirely, while preserving its saved metadata for Metadata Reports and the management views.

## Validation and repair

The form checks required values, types, formats and constraints before save. When an existing metadata is not compliant, the repair action applies safe best-effort changes and highlights any fields that still need human review.
