---
url: https://simpleasyty.com/simple-db/templates/regional-sales/
language: en
---

Simple DB

# Regional sales & VAT — Simple DB

Explore regional sales, product revenue and recorded VAT from one relational dataset.

Name in the app: `Regional sales & VAT` · Template version: 1.9.1

## Who it is for

Sales analysts and finance operations

## The business problem

Regional reporting requires consistent links between countries, customers, products and sales. The included SQL aggregates the sample dataset without copying totals into separate reports.

## What you can do

- Compare sales with country goals.

- Inspect product and monthly revenue queries.

- Use recorded VAT values for analysis; this is not a tax calculation service.

## Included tables and data model

- `countries`

- `customers`

- `products`

- `sellings`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `customers``countries`

- `sellings``customers`

- `sellings``products`

**Table definitions** 

```sql
CREATE TABLE countries (
  id INT NOT NULL AUTO_INCREMENT,
  code CHAR(2) NOT NULL,
  name VARCHAR(128) NOT NULL,
  vat_rate DECIMAL(5, 2) NOT NULL DEFAULT 0.00,
  sales_goal DECIMAL(14, 2) NOT NULL DEFAULT 0.00,
  currency CHAR(3) NOT NULL DEFAULT 'EUR',
  PRIMARY KEY (id),
  UNIQUE KEY uq_countries_code (code),
  KEY idx_countries_name (name)
)
```

```sql
CREATE TABLE customers (
  id INT NOT NULL AUTO_INCREMENT,
  country_id INT NOT NULL,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_customers_country (country_id),
  KEY idx_customers_name (name)
)
```

```sql
CREATE TABLE products (
  id INT NOT NULL AUTO_INCREMENT,
  sku VARCHAR(64) NOT NULL,
  name VARCHAR(255) NOT NULL,
  unit_price DECIMAL(12, 2) NOT NULL,
  category VARCHAR(128) NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_products_sku (sku),
  KEY idx_products_category (category)
)
```

```sql
CREATE TABLE sellings (
  id INT NOT NULL AUTO_INCREMENT,
  customer_id INT NOT NULL,
  product_id INT NOT NULL,
  quantity INT NOT NULL DEFAULT 1,
  unit_price DECIMAL(12, 2) NOT NULL,
  sold_at DATE NOT NULL,
  PRIMARY KEY (id),
  KEY idx_sellings_customer (customer_id),
  KEY idx_sellings_product (product_id),
  KEY idx_sellings_sold_at (sold_at)
)
```

```sql
CREATE VIEW selling_lines AS
SELECT
  s.id AS selling_id,
  s.sold_at,
  s.quantity,
  s.unit_price,
  ROUND(s.quantity * s.unit_price, 2) AS net_amount,
  c.id AS country_id,
  c.code AS country_code,
  c.name AS country,
  c.vat_rate,
  ROUND(s.quantity * s.unit_price * c.vat_rate / 100, 2) AS vat_amount,
  ROUND(
    s.quantity * s.unit_price * (1 + c.vat_rate / 100),
    2
  ) AS gross_amount,
  cu.id AS customer_id,
  cu.name AS customer_name,
  p.id AS product_id,
  p.sku AS product_sku,
  p.name AS product_name,
  p.category AS product_category
FROM sellings s
JOIN customers cu ON cu.id = s.customer_id
JOIN countries c ON c.id = cu.country_id
JOIN products p ON p.id = s.product_id
```

```sql
CREATE VIEW country_sales_vs_goal AS
SELECT
  c.name AS country,
  c.code AS country_code,
  c.currency,
  c.vat_rate,
  c.sales_goal AS goal,
  COALESCE(
    ROUND(SUM(s.quantity * s.unit_price), 2),
    0
  ) AS actual
FROM countries c
LEFT JOIN customers cu ON cu.country_id = c.id
LEFT JOIN sellings s ON s.customer_id = cu.id
GROUP BY c.id, c.name, c.code, c.currency, c.vat_rate, c.sales_goal
```

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `selling_lines` · SQL view

Result presentation: Cards, Table

- `country_sales_vs_goal` · SQL view

Result presentation: Metrics

- `sales_vs_goal_by_country` · Saved query

Result presentation: Metrics

- `vat_collected_by_country` · Saved query

Result presentation: Metrics, Chart

- `top_products` · Saved query

Result presentation: Metrics, Chart

- `recent_sellings` · Saved query

Result presentation: Cards

- `total_net_revenue_2026` · Saved query

Result presentation: Metrics, Inline value

- `sales_by_cuatrimestre` · Saved query

Result presentation: Chart

- `sales_by_month` · Saved query

Result presentation: Chart, Metrics

- `sales_by_quarter` · Saved query

Result presentation: Chart

- `monthly_sales_by_country` · Saved query

Result presentation: Chart

- `sales_by_category` · Saved query

Result presentation: Metrics, Chart

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

### `sales_vs_goal_by_country`

```sql
SELECT
  c.name AS country,
  COALESCE(ROUND(SUM(s.quantity * s.unit_price), 2), 0) AS actual,
  c.sales_goal AS goal
FROM countries c
LEFT JOIN customers cu ON cu.country_id = c.id
LEFT JOIN sellings s ON s.customer_id = cu.id
GROUP BY c.id, c.name, c.sales_goal
ORDER BY c.name
```

### `vat_collected_by_country`

```sql
SELECT
  c.name AS country,
  c.code AS country_code,
  ROUND(SUM(s.quantity * s.unit_price * c.vat_rate / 100), 2) AS vat_collected,
  ROUND(SUM(s.quantity * s.unit_price), 2) AS net_revenue,
  ROUND(SUM(s.quantity * s.unit_price * (1 + c.vat_rate / 100)), 2) AS gross_revenue
FROM sellings s
JOIN customers cu ON cu.id = s.customer_id
JOIN countries c ON c.id = cu.country_id
GROUP BY c.id, c.name, c.code
ORDER BY vat_collected DESC
```

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

```sql
INSERT INTO countries (id, code, name, vat_rate, sales_goal, currency) VALUES
  (1, 'ES', 'Spain', 21.00, 125000.00, 'EUR'),
  (2, 'FR', 'France', 20.00, 120000.00, 'EUR'),
  (3, 'DE', 'Germany', 19.00, 180000.00, 'EUR'),
  (4, 'PT', 'Portugal', 23.00, 58000.00, 'EUR'),
  (5, 'NL', 'Netherlands', 21.00, 100000.00, 'EUR')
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
