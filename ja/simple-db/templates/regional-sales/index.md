---
url: https://simpleasyty.com/ja/simple-db/templates/regional-sales/
language: ja
---

Simple DB

# 地域別売上と VAT — Simple DB

地域別売上、商品収益、記録された VAT を一つのリレーショナルデータセットで分析します。

アプリ内の名前: `Regional sales & VAT` · テンプレートのバージョン: 1.9.1

## 対象チーム

営業分析と経理業務のチーム

## 解決する業務上の課題

地域別レポートには国、顧客、商品、売上の一貫した関連付けが必要です。付属 SQL でサンプルデータを集計し、合計の転記を減らせます。

## できること

- 国別目標と売上を比較できます。

- 商品別・月別の収益クエリを確認できます。

- 記録済みの税額を分析します。税額計算サービスではありません。

## 含まれるテーブルとデータモデル

- `countries`

- `customers`

- `products`

- `sellings`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `customers``countries`

- `sellings``customers`

- `sellings``products`

**テーブル定義** 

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

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `selling_lines` · SQL ビュー

結果の表示: カード, テーブル

- `country_sales_vs_goal` · SQL ビュー

結果の表示: 指標

- `sales_vs_goal_by_country` · 保存済みクエリ

結果の表示: 指標

- `vat_collected_by_country` · 保存済みクエリ

結果の表示: 指標, チャート

- `top_products` · 保存済みクエリ

結果の表示: 指標, チャート

- `recent_sellings` · 保存済みクエリ

結果の表示: カード

- `total_net_revenue_2026` · 保存済みクエリ

結果の表示: 指標, インライン値

- `sales_by_cuatrimestre` · 保存済みクエリ

結果の表示: チャート

- `sales_by_month` · 保存済みクエリ

結果の表示: チャート, 指標

- `sales_by_quarter` · 保存済みクエリ

結果の表示: チャート

- `monthly_sales_by_country` · 保存済みクエリ

結果の表示: チャート

- `sales_by_category` · 保存済みクエリ

結果の表示: 指標, チャート

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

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

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO countries (id, code, name, vat_rate, sales_goal, currency) VALUES
  (1, 'ES', 'Spain', 21.00, 125000.00, 'EUR'),
  (2, 'FR', 'France', 20.00, 120000.00, 'EUR'),
  (3, 'DE', 'Germany', 19.00, 180000.00, 'EUR'),
  (4, 'PT', 'Portugal', 23.00, 58000.00, 'EUR'),
  (5, 'NL', 'Netherlands', 21.00, 100000.00, 'EUR')
```

## このテンプレートのインストール

- Confluence Cloud 管理者に、Marketplace から Simple DB をインストールしてもらいます。

- Apps → Simple DB → Templates を開き、元のカタログ名でテンプレートを探して、含まれるオブジェクトを確認します。

- Install を選び、プロジェクト、名前の接頭辞、サンプルデータの選択を確認して実行します。インストール後は Studio でオブジェクトを開きます。

- サンプルレコードとクエリを業務に合わせて変更します。更新や置き換えの前に影響を確認し、必要なデータを保全してください。

## 保存とアクセス

リレーショナルデータは Atlassian Forge SQL、補助的な設定は Forge KVS を使用します。アクセスにはアプリ、オブジェクト、ページの権限が関係します。Confluence と Jira のインストールは別々のデータベースを持ちます。業務データを入れる前に、保存、保持、アクセスの説明を確認してください。

## 関連ドキュメント

- [テンプレートを使う](https://simpleasyty.com/ja/simple-db/docs/templates/)

- [名前付き SQL パラメーターを使う](https://simpleasyty.com/ja/simple-db/docs/sql-parameters/)

- [アクセスと共有](https://simpleasyty.com/ja/simple-db/docs/access/)

- [データ所在地](https://simpleasyty.com/ja/simple-db/docs/data-residency/)

- [Forge での保存](https://simpleasyty.com/ja/simple-db/docs/forge-storage/)

## Simple DB

[Atlassian Marketplace で見る](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Marketplace のレビューを読む・書く](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

すべての利用者からのフィードバックを歓迎します。レビューは任意で、サポートや報酬とは関係ありません。

[サポートへの連絡・フィードバック](https://simpleasyty.com/ja/support/)
