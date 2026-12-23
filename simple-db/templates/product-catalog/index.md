---
url: https://simpleasyty.com/simple-db/templates/product-catalog/
language: en
---

Simple DB

# Product catalog — Simple DB

Maintain products and price-list records with queries for active SKUs and category analysis.

Name in the app: `Product catalog` · Template version: 1.9.0

## Who it is for

Product operations and commercial teams

## The business problem

When products and prices share a single repeated list, product details drift between records. This model keeps the product identity separate from its price-list entries.

## What you can do

- Browse active products.

- Review prices by category.

- Maintain one product record across multiple price-list entries.

## Included tables and data model

- `products`

- `price_list_items`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `price_list_items``products`

**Table definitions** 

```sql
CREATE TABLE products (
  id INT NOT NULL AUTO_INCREMENT,
  sku VARCHAR(64) NOT NULL,
  name VARCHAR(255) NOT NULL,
  category VARCHAR(128) NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Active',
  description VARCHAR(1024) NULL,
  cost DECIMAL(12, 2) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_products_sku (sku),
  KEY idx_products_status (status),
  KEY idx_products_category (category)
)
```

```sql
CREATE TABLE price_list_items (
  id INT NOT NULL AUTO_INCREMENT,
  product_id INT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  unit_price DECIMAL(12, 2) NOT NULL,
  is_default TINYINT(1) NOT NULL DEFAULT 0,
  effective_from DATE NULL,
  PRIMARY KEY (id),
  KEY idx_price_product (product_id)
)
```

```sql
CREATE VIEW active_skus AS
SELECT
  p.sku,
  p.name,
  p.category,
  p.status,
  p.cost,
  pli.currency,
  pli.unit_price,
  ROUND((pli.unit_price - p.cost) / pli.unit_price * 100, 1) AS margin_pct
FROM products p
LEFT JOIN price_list_items pli ON pli.product_id = p.id AND pli.is_default = 1
WHERE p.status = 'Active'
```

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `active_skus` · SQL view

Result presentation: Cards, Table

- `price_by_category` · Saved query

Result presentation: Metrics, Chart

- `sku_count_by_status` · Saved query

Result presentation: Metrics, Chart

- `active_sku_count` · Saved query

Result presentation: Metrics, Inline value

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

### `price_by_category`

```sql
SELECT
  category,
  ROUND(AVG(unit_price), 2) AS avg_unit_price,
  ROUND(AVG(cost), 2) AS avg_cost
FROM active_skus
GROUP BY category
ORDER BY avg_unit_price DESC
```

### `sku_count_by_status`

```sql
SELECT
  status,
  COUNT(*) AS sku_count
FROM products
GROUP BY status
ORDER BY status
```

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

```sql
INSERT INTO products (id, sku, name, category, status, description, cost) VALUES
  (1, 'PLT-100', 'Platform Starter', 'Subscription', 'Active', 'Entry plan for small teams', 8.00),
  (2, 'PLT-200', 'Platform Growth', 'Subscription', 'Active', 'Includes automation', 22.00),
  (3, 'PLT-ENT', 'Platform Enterprise', 'Subscription', 'Active', 'SSO, audit, and priority support', 90.00),
  (4, 'PLT-LEG', 'Legacy Desktop', 'Subscription', 'Retired', 'No longer sold', 7.00),
  (5, 'SVC-ONB', 'Onboarding package', 'Services', 'Active', 'Two-week guided setup', 1400.00),
  (6, 'SVC-TRN', 'Admin training', 'Services', 'Active', 'Half-day live workshop', 600.00),
  (7, 'SVC-MIG', 'Data migration', 'Services', 'Active', 'Import from spreadsheets and legacy tools', 2100.00),
  (8, 'ADD-SSO', 'SSO and SCIM', 'Add-on', 'Active', 'Identity provider integration', 3.00),
  (9, 'ADD-AUD', 'Audit log retention', 'Add-on', 'Active', 'Extended 24-month audit history', 4.00),
  (10, 'ADD-API', 'API burst pack', 'Add-on', 'Retired', 'Superseded by Platform Enterprise', 2.00),
  (11, 'HW-KEY', 'Security key', 'Hardware', 'Active', 'FIDO2 hardware token', 18.00),
  (12, 'HW-ROOM', 'Conference room kit', 'Hardware', 'Active', 'Camera, speakerphone, and mount', 310.00),
  (13, 'HW-BADGE', 'Badge reader', 'Hardware', 'Retired', 'End of life', 40.00)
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
