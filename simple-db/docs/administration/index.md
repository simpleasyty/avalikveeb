---
url: https://simpleasyty.com/simple-db/docs/administration/
language: en
---

ADMINISTRATION & TROUBLESHOOTING

# Administer app access and database objects

Understand the difference between site administration, app access and object-level Read, Write and Admin.

## Control entry to the app

Administration on the app page controls who may open Simple DB. Review the allowed people or groups for the site. Installing and managing the Confluence app is a site-administration task; admitting someone to the app is separate from granting them access to every database object.

## Grant the capability each task needs

Open the source object’s Properties → Restrictions. Read allows inspection; Write includes reading and changing eligible data, descriptions and reusable result views; Admin additionally manages object restrictions and physical-table schema. Presentation settings do not grant SQL write access. Confluence page permissions still apply to embedded content.

## Operate shared views and processes

Use Properties → Result views to curate source presentations, choose the default and manage their order with the required Write access. Use Processes to inspect queued, active, completed, failed and cancelled work, review errors and choose whether to resume or remove a process. Check for already committed changes before a retry.

## Check feature availability

SQL Builder, SQL View/AST tabs, Ask Rovo and integration discovery depend on installation settings or platform availability. Table, Chart, Cards and Metrics are available for suitable read results. Object Admin is not an instruction to enable internal developer tools. Explain unavailable controls using the installation’s actual configuration rather than promising every option to every user.
