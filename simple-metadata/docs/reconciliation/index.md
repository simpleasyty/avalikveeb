---
url: https://simpleasyty.com/simple-metadata/docs/reconciliation/
language: en
---

ADMINISTRATION & TROUBLESHOOTING

# Schema reconciliation and processes

Apply schema changes responsibly when metadata already exists.

## Review impact

When a definition change affects saved metadata, the update flow previews its impact and can ask for decisions before it is saved.

## Track background work

The Processes tab shows reconciliation and cleanup jobs. Schema deletion hides the schema immediately and schedules removal of its SQL data, retained metadata history and known matching macros on affected pages.

## Why reconciliation exists

Changing a schema does not silently rewrite every saved document. The update flow previews the impact of a definition change so an administrator can understand which metadata need validation, repair or reindexing.

After save, background reconciliation processes work through affected metadata. The Processes view is the place to monitor that work instead of assuming a large update is immediate.

## Deletion and cleanup

Deleting a schema hides it immediately and schedules removal of its SQL data, retained metadata history and known matching macros on affected pages. Follow cleanup progress in the Processes tab. Review the impact carefully: deleting a schema is different from hiding a capture macro on one page.
