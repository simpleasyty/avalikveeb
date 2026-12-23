---
url: https://simpleasyty.com/ja/simple-db/templates/leave-tracker/
language: ja
---

Simple DB

# 休暇・有給休暇管理 — Simple DB

再利用できるクエリで休暇残高、申請、承認待ちを確認します。

アプリ内の名前: `Leave & PTO tracker` · テンプレートのバージョン: 2.3.1

## 対象チーム

人事業務とチームマネージャー

## 解決する業務上の課題

従業員と年度の関係を明確にすると、休暇申請と残高を確認しやすくなります。このテンプレートはチーム独自の運用に使うレコードとクエリを提供します。

## できること

- 承認待ちの申請を確認できます。

- 付与日数と記録済み使用日数を比較できます。

- 承認用サンプルクエリを運用に合わせて変更できます。給与システムとの同期は含みません。

## 含まれるテーブルとデータモデル

- `leave_balances`

- `leave_requests`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `leave_requests``leave_balances`

**テーブル定義** 

```sql
CREATE TABLE leave_balances (
  id INT NOT NULL AUTO_INCREMENT,
  employee_name VARCHAR(255) NOT NULL,
  employee_email VARCHAR(255) NOT NULL,
  year INT NOT NULL,
  entitlement_days DECIMAL(6, 1) NOT NULL,
  used_days DECIMAL(6, 1) NOT NULL DEFAULT 0,
  PRIMARY KEY (id),
  UNIQUE KEY uq_balance_email_year (employee_email, year),
  KEY idx_balance_name (employee_name)
)
```

```sql
CREATE TABLE leave_requests (
  id INT NOT NULL AUTO_INCREMENT,
  balance_id INT NOT NULL,
  leave_type VARCHAR(64) NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  days_requested DECIMAL(6, 1) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Pending',
  notes VARCHAR(512) NULL,
  requested_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  decided_at TIMESTAMP NULL,
  PRIMARY KEY (id),
  KEY idx_leave_balance (balance_id),
  KEY idx_leave_status (status)
)
```

```sql
CREATE VIEW pending_approvals AS
SELECT r.id, b.employee_name, r.leave_type, r.start_date, r.end_date, r.days_requested, r.requested_at
FROM leave_requests r
JOIN leave_balances b ON b.id = r.balance_id
WHERE r.status = 'Pending'
```

```sql
CREATE VIEW leave_balance_status AS
SELECT
  b.id,
  b.employee_name,
  b.year,
  b.entitlement_days AS goal,
  b.used_days AS actual,
  (b.entitlement_days - b.used_days) AS remaining
FROM leave_balances b
```

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `pending_approvals` · SQL ビュー

結果の表示: カード

- `leave_balance_status` · SQL ビュー

結果の表示: 指標

- `leave_by_type` · 保存済みクエリ

結果の表示: 指標, チャート

- `requests_by_status` · 保存済みクエリ

結果の表示: 指標, チャート

- `pending_days_total` · 保存済みクエリ

結果の表示: 指標, インライン値

- `approve_leave` · 保存済みクエリ

結果の表示: ステータス

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

### `leave_by_type`

```sql
SELECT
  leave_type,
  SUM(days_requested) AS total_days,
  COUNT(*) AS request_count
FROM leave_requests
WHERE status <> 'Denied'
GROUP BY leave_type
ORDER BY total_days DESC
```

### `requests_by_status`

```sql
SELECT
  status,
  COUNT(*) AS request_count,
  SUM(days_requested) AS total_days
FROM leave_requests
GROUP BY status
ORDER BY FIELD(status, 'Pending', 'Approved', 'Denied')
```

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO leave_balances (id, employee_name, employee_email, year, entitlement_days, used_days) VALUES
  (1, 'Priya Shah', 'priya@example.com', 2026, 25.0, 9.0),
  (2, 'Noah Kim', 'noah@example.com', 2026, 25.0, 14.0),
  (3, 'Elena Soto', 'elena@example.com', 2026, 22.0, 6.0),
  (4, 'Omar Hassan', 'omar@example.com', 2026, 25.0, 22.0),
  (5, 'Lily Chen', 'lily@example.com', 2026, 20.0, 3.0),
  (6, 'Marcus Reed', 'marcus@example.com', 2026, 25.0, 11.0),
  (7, 'Aiko Tanaka', 'aiko@example.com', 2026, 24.0, 20.0),
  (8, 'Sofia Duarte', 'sofia@example.com', 2026, 22.0, 15.0)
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
