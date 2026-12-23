---
url: https://simpleasyty.com/simple-metadata/docs/introduction/
language: en
---

GETTING STARTED

# Introduction

Turn Confluence pages into structured, validated, reportable data.

See it in action

Public snapshot displayed with Simple Tables; live macros require sign-in and access.

[Open the public preview](https://simpleasyty-demo.atlassian.net/wiki/spaces/METADATADEMO/overview)

## Runs on Atlassian

Simpleasyty develops Simple Metadata on Atlassian Forge. The app has the Runs on Atlassian badge: Atlassian hosts its compute and storage and checks requirements for data residency and external connections. Captured metadata is not stored in a separate Simpleasyty database.

- [**Runs on Atlassian** Understand how Simple Metadata uses Atlassian Forge for compute and storage, and what to review before installation.](https://simpleasyty.com/simple-metadata/docs/runs-on-atlassian/)

## Why structured metadata matters

Details such as owner, status and next review date often vary from one Confluence page to another. A schema gives pages the same fields and rules, so teams can check values and compare them in reports across pages.

## Where the data comes from

Authors enter values through the Simple Metadata macro on a page. You can also import existing Page Properties or bring in schemas from a JSON or YAML package. Page Properties import copies the values; it does not keep them in sync.

## Where the data is stored

Metadata is linked to Confluence pages, but its values live in the app's Forge storage rather than in page content. Live schemas, metadata and report indexes use Forge SQL; history and schema revisions use Forge KVS. There is no storage selector for individual records.

- [**Data residency** See how Forge storage follows the location of your Atlassian site.](https://simpleasyty.com/simple-metadata/docs/data-residency/)

- [**Storage in Forge** See which records use Forge SQL and Forge KVS.](https://simpleasyty.com/simple-metadata/docs/forge-storage/)
