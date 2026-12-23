---
url: https://simpleasyty.com/ja/simple-db/templates/lightweight-crm/
language: ja
---

Simple DB

# 軽量 CRM — Simple DB

企業、連絡先、商談を関連付け、再利用できる SQL でパイプラインを集計します。

アプリ内の名前: `Lightweight CRM` · テンプレートのバージョン: 2.3.1

## 対象チーム

営業企画とアカウント担当チーム

## 解決する業務上の課題

顧客情報、連絡先、予測を別々の表で管理すると、商談の背景を把握しにくくなります。このモデルでは商談と連絡先を企業に結び付けます。

## できること

- 未完了の商談をステージや担当者別に確認できます。

- 付属クエリで企業別のパイプラインと目標を比較できます。

- 同じレコードをテーブル、カード、指標表示で再利用できます。

## 含まれるテーブルとデータモデル

- `accounts`

- `contacts`

- `deals`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `contacts``accounts`

- `deals``accounts`

**テーブル定義** 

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

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `open_deals` · SQL ビュー

結果の表示: カード

- `pipeline_by_stage` · 保存済みクエリ

結果の表示: 指標, チャート

- `won_by_month` · 保存済みクエリ

結果の表示: チャート, 指標

- `deals_by_owner` · 保存済みクエリ

結果の表示: 指標, チャート

- `pipeline_vs_quota` · 保存済みクエリ

結果の表示: 指標

- `pipeline_open_total` · 保存済みクエリ

結果の表示: 指標, インライン値

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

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

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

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
