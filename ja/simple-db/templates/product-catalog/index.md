---
url: https://simpleasyty.com/ja/simple-db/templates/product-catalog/
language: ja
---

Simple DB

# 商品カタログ — Simple DB

商品と価格表を管理し、有効な SKU やカテゴリ別の価格を確認します。

アプリ内の名前: `Product catalog` · テンプレートのバージョン: 1.9.0

## 対象チーム

商品企画と営業業務のチーム

## 解決する業務上の課題

価格表ごとに商品情報を繰り返すと内容にずれが生じます。このモデルは商品そのものと価格表のレコードを分けます。

## できること

- 有効な商品を閲覧できます。

- カテゴリ別の価格を確認できます。

- 一つの商品レコードを複数の価格表で利用できます。

## 含まれるテーブルとデータモデル

- `products`

- `price_list_items`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `price_list_items``products`

**テーブル定義** 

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

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `active_skus` · SQL ビュー

結果の表示: カード, テーブル

- `price_by_category` · 保存済みクエリ

結果の表示: 指標, チャート

- `sku_count_by_status` · 保存済みクエリ

結果の表示: 指標, チャート

- `active_sku_count` · 保存済みクエリ

結果の表示: 指標, インライン値

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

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

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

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
