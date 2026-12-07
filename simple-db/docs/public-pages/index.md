---
url: https://simpleasyty.com/simple-db/docs/public-pages/
language: en
---

ACCESS & SECURITY

# Publish read-only results on public pages

Explicitly allow anonymous macro reading and choose exactly which SQL data may be public.

## Enable a public result explicitly

In the Confluence Simple DB or Simple DB value macro editor, enable Allow anonymous reading on public pages and save the macro. The published Confluence page itself must allow anonymous access. Without this opt-in, normal viewer authorization applies; this option does not make the SQL Studio public.

## Use SELECT and fixed parameters

Public reading publishes a prepared SELECT with fixed parameters for that macro occurrence. Reader-exposed parameters and writes are not supported. The query and presentation are captured when saved; save the macro again to publish later query or view changes. Database rows are queried at read time rather than frozen as an exported copy.

## Select only public columns

The complete selected result is publicly readable, including columns hidden by the presentation. Restrict columns and rows in the SQL SELECT and WHERE clauses; hiding a column or a filter bar is not a security boundary. Never publish a source that selects confidential fields.

## Access checks and withdrawal

Public reads recheck the publishing author’s app and source permissions and whether the published page permits anonymous access. Removing that access stops the delegated read. To withdraw a public presentation, disable anonymous reading and save the macro, or restrict anonymous access to its page. Test the published page signed out.
