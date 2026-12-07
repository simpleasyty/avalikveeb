---
url: https://simpleasyty.com/simple-tables/docs/forge-storage/
language: en
---

STORAGE & PRIVACY

# Atlassian Store: table data in Forge

Atlassian Store saves static table rows in Atlassian-hosted Forge storage. The macro keeps a reference instead of embedding the rows in the page or an attachment.

See it in action

Public demo in English · No sign-in required

[Try the live example](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133332995)[All demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Choose where a table is saved

For tables made from pasted or uploaded data, Store as decides where Simple Tables keeps the rows. Your administrator chooses which options are available; changing the storage location does not change how the table works.

| Store as | Where the source rows live | Best fit |
| --- | --- | --- |
| Page Content | Embedded in macro configuration, up to 100 KB. | Small static datasets stored with the page. |
| [Attachment](https://simpleasyty.com/simple-tables/docs/save-attachments/) | A file attached to the Confluence page. | Table data that should travel with page or space exports. |
| [Atlassian Store](https://simpleasyty.com/simple-tables/docs/forge-storage/#editors-store) | Atlassian-hosted Forge storage, up to 5 MB per table. | Static rows kept separate from page content and attachments. |

## Administrators: set the site policy

Site settings control which storage methods editors can choose and which one is selected by default for new tables.

- 1

### Open Apps → Simple Tables → Settings

Only confirmed Confluence administrators can manage this tab.

- 2

### Enable Atlassian Store

Choose which strategies editors may use. At least one must remain enabled. Drag an enabled strategy to the top to make it the default.

- 3

### Save changes

The policy applies to future saves. Existing tables keep loading from their current storage; this does not bulk-migrate their data.

## Editors: save a table in Atlassian Store

Use this option for pasted or uploaded table data when you want the rows stored in Atlassian Store instead of the page content or an attachment.

- 1

### Prepare a static table

Paste or upload data in the Simple Table macro, then continue to table setup. Live URL, Join and native-table sources do not use this storage selector.

- 2

### Choose Store as → Atlassian Store

The selector is in the editor footer. The option is available when the administrator enables it and the serialized data fits the 5 MB limit.

- 3

### Submit and publish

The rows are saved to Forge and the macro references them. Optionally enable Data storage under Display → Context to show the storage location beside pagination.

## Confidential and Incognito

Both options use Atlassian Store, but they serve different purposes. Choose the guide that matches how you want to handle or protect your table data.

- [**Confidential** Confidential selects and locks Atlassian Store. It is a handling label, not an access restriction.](https://simpleasyty.com/simple-tables/docs/confidential-label/)

- [**Incognito** Incognito also locks Atlassian Store and withholds protected columns and dependent formulas from readers without page-edit permission. Existing tables must be saved again to apply this protection.](https://simpleasyty.com/simple-tables/docs/incognito-mode/)

## Privacy and storage limits

Table content can contain personal information, such as names or email addresses, whichever storage method you choose. Atlassian Store stores it within Atlassian infrastructure, without sending it to a Simpleasyty-operated external data store.

Forge storage supports the host site’s data residency and Atlassian’s encryption policies. Analytics may report the storage mode, but not table values or attachment contents. External sources and explicit Rovo actions have separate data flows.

### Access

Confluence page and space restrictions control the audience; writing requires page-edit permission. Enabled downloads, copying and screenshots remain possible.

### Copies

a copied page or macro initially shares the stored data. Its first save on another page creates a separate payload.

### Exports

Forge source rows are not included as page content or attachments in page exports. The rendered table remains visible; choose Attachment when table data needs to travel with exports.

### Uninstalling

export first. Atlassian retains hosted app data for 28 days; reinstalling does not restore it automatically. Recovery requires the app developer and Atlassian.

Tip

Switching storage does not erase previous inline content, attachments, page history or exported copies.

## Atlassian references

These Atlassian guides explain how Forge stores app data, where it is hosted and what happens after an app is uninstalled.

- [**Forge storage and encryption** How Atlassian stores and protects app data in Forge.](https://developer.atlassian.com/platform/forge/storage-reference/kvs/)

- [**Forge data residency** How Forge storage follows the data residency of your Atlassian site.](https://developer.atlassian.com/platform/forge/data-residency/)

- [**Retention after uninstall** How long Atlassian retains hosted app data after uninstall.](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)

DATA STORAGE

## Continue your storage review

Understand page attachments, confidential labels and data flows before choosing your site policy.

[**Save as an attachment**](https://simpleasyty.com/simple-tables/docs/save-attachments/)[**Confidential label**](https://simpleasyty.com/simple-tables/docs/confidential-label/)[**Data egress**](https://simpleasyty.com/simple-tables/docs/data-egress/)
