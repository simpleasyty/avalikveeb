---
url: https://simpleasyty.com/simple-db/templates/lightweight-crm/
language: en
---

Simple DB

# Lightweight CRM — Simple DB

Manage accounts, contacts and opportunities together, with reusable SQL for pipeline reporting.

Name in the app: `Lightweight CRM` · Template version: 2.3.1

## Who it is for

Sales operations and account teams

## The business problem

A deal list loses its context when customer details, contacts and forecasts live in separate spreadsheets. This model connects each opportunity and contact to an account.

## What you can do

- Review open opportunities by stage and owner.

- Compare account pipeline with a quota using the included query.

- Reuse the same records in table, card and metric views.

## Included tables and data model

- `accounts`

- `contacts`

- `deals`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `contacts``accounts`

- `deals``accounts`

**Table definitions** 

```sql
CREATE TABLE accounts (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  industry VARCHAR(128) NULL,
  website VARCHAR(255) NULL,
  pipeline_quota DECIMAL(12, 2) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_accounts_name (name)
)
```

```sql
CREATE TABLE contacts (
  id INT NOT NULL AUTO_INCREMENT,
  account_id INT NOT NULL,
  full_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NULL,
  title VARCHAR(128) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_contacts_account (account_id),
  KEY idx_contacts_email (email)
)
```

```sql
CREATE TABLE deals (
  id INT NOT NULL AUTO_INCREMENT,
  account_id INT NOT NULL,
  name VARCHAR(255) NOT NULL,
  stage VARCHAR(32) NOT NULL DEFAULT 'Lead',
  amount DECIMAL(12, 2) NULL,
  owner_name VARCHAR(255) NULL,
  close_date DATE NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_deals_account (account_id),
  KEY idx_deals_stage (stage)
)
```

```sql
CREATE VIEW open_deals AS
SELECT d.id, d.name, d.stage, d.amount, d.owner_name, d.close_date, a.name AS account_name
FROM deals d
JOIN accounts a ON a.id = d.account_id
WHERE d.stage NOT IN ('Won', 'Lost')
```

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `open_deals` · SQL view

Result presentation: Cards

- `pipeline_by_stage` · Saved query

Result presentation: Metrics, Chart

- `won_by_month` · Saved query

Result presentation: Chart, Metrics

- `deals_by_owner` · Saved query

Result presentation: Metrics, Chart

- `pipeline_vs_quota` · Saved query

Result presentation: Metrics

- `pipeline_open_total` · Saved query

Result presentation: Metrics, Inline value

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

### `pipeline_by_stage`

```sql
SELECT stage, COUNT(*) AS deal_count, COALESCE(SUM(amount), 0) AS total_amount
FROM deals
GROUP BY stage
ORDER BY FIELD(stage, 'Lead', 'Qualified', 'Proposal', 'Negotiation', 'Won', 'Lost')
```

### `won_by_month`

```sql
SELECT
  DATE_FORMAT(close_date, '%Y-%m') AS month,
  COALESCE(SUM(amount), 0) AS won_amount,
  COUNT(*) AS won_deals
FROM deals
WHERE stage = 'Won' AND close_date IS NOT NULL
GROUP BY DATE_FORMAT(close_date, '%Y-%m')
ORDER BY month
```

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

```sql
INSERT INTO accounts (id, name, industry, website, pipeline_quota) VALUES
  (1, 'Northwind Labs', 'Technology', 'https://northwind.example', 80000.00),
  (2, 'Contoso Health', 'Healthcare', 'https://contoso.example', 180000.00),
  (3, 'Adventure Works', 'Manufacturing', 'https://adventure.example', 60000.00),
  (4, 'Fabrikam Retail', 'Retail', 'https://fabrikam.example', 90000.00),
  (5, 'Litware Finance', 'Financial Services', 'https://litware.example', 200000.00),
  (6, 'Tailspin Logistics', 'Logistics', 'https://tailspin.example', 75000.00),
  (7, 'Wingtip Energy', 'Energy', 'https://wingtip.example', 110000.00)
```

## Install this template

- Ask a Confluence Cloud administrator to install Simple DB from Marketplace.

- Open Apps → Simple DB → Templates, find the template by its original catalog name and inspect the included objects.

- Choose Install, review the project, object-name prefix and sample-data options, then confirm. Open the installed objects in Studio.

- Adapt the sample records and queries. Review the impact and preserve your data before updating or replacing installed objects.

## Storage and access

Relational data uses Atlassian Forge SQL; supporting configuration uses Forge KVS. Access depends on app, object and page permissions. Confluence and Jira installations have separate databases. Review the linked storage, retention and access documentation before adding operational data.

## Related documentation

- [Use templates](https://simpleasyty.com/simple-db/docs/templates/)

- [Use named SQL parameters](https://simpleasyty.com/simple-db/docs/sql-parameters/)

- [Access and sharing](https://simpleasyty.com/simple-db/docs/access/)

- [Data residency](https://simpleasyty.com/simple-db/docs/data-residency/)

- [Storage in Forge](https://simpleasyty.com/simple-db/docs/forge-storage/)

## Simple DB

[View on Atlassian Marketplace](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Read or write a Marketplace review](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

Feedback is welcome from every user. Reviews are voluntary and are not tied to support or rewards.

[Contact support or share feedback](https://simpleasyty.com/support/)
