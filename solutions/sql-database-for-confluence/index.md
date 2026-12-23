---
url: https://simpleasyty.com/solutions/sql-database-for-confluence/
language: en
---

Simple DB

# SQL and relational databases for Confluence

Create relational tables in Atlassian Forge SQL and share reusable query results through Simple DB.

## The business problem

A page table is useful for a list. A relational model becomes useful when the same customer, product or project must be referenced by many records and queried consistently.

## Example workflow

- Start with Product catalog or Regional sales to inspect primary keys and logical relationships. Forge SQL does not enforce foreign keys.

- Use Studio to review a SELECT or JOIN, then save a query or SQL view. Check the real object names and any installation prefix.

- Choose an appropriate result view and configure app, object and page access before sharing. Validate SQL against the documented Forge SQL statement and resource limits.

## Limits and decisions

Confluence and Jira installations use separate databases. Views, macros and result editing have their own permissions and eligibility rules. Do not treat page visibility alone as the database authorization model.

## Simple DB templates

- [Regional sales & VAT](https://simpleasyty.com/simple-db/templates/regional-sales/)

- [Product catalog](https://simpleasyty.com/simple-db/templates/product-catalog/)

## Related documentation

- [Use SQL Studio](https://simpleasyty.com/simple-db/docs/sql-studio/)

- [Tables, views and queries](https://simpleasyty.com/simple-db/docs/database-objects/)

- [Access and sharing](https://simpleasyty.com/simple-db/docs/access/)

- [Database reliability and SQL limits](https://simpleasyty.com/simple-db/docs/storage-and-limits/)

## Simple DB

[View on Atlassian Marketplace](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Read or write a Marketplace review](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

Feedback is welcome from every user. Reviews are voluntary and are not tied to support or rewards.

[Contact support or share feedback](https://simpleasyty.com/support/)
