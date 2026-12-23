---
url: https://simpleasyty.com/ja/simple-db/templates/codegeist-2026-horizon/
language: ja
---

Simple DB

# Codegeist 2026 — Project Horizon のリリース準備 — Simple DB

確認項目、証拠、承認を結び付け、リリース準備をレビューします。

アプリ内の名前: `Codegeist 2026 — Project Horizon` · テンプレートのバージョン: 1.0.0

## 対象チーム

リリース責任者、運用、セキュリティ、コンプライアンスのチーム

## 解決する業務上の課題

リリース判断にはステータスだけでなく根拠が必要です。この架空のサンプルは必須の確認項目を担当者、証拠、承認に結び付け、最後の阻害要因と変更後の結果を確認できるようにします。

## できること

- 必須12項目中11項目が準備済みの状態から、復旧テストの未承認項目を見つけます。

- 承認者を記録し、関連する証拠を確認してから、更新後の準備状況をレビューします。

- 保存済みクエリとビューを Confluence ページで再利用できます。準備状況は判断を支援するもので、リリースを許可するものではありません。

## 含まれるテーブルとデータモデル

- `launches`

- `areas`

- `controls`

- `evidence`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `areas``launches`

- `controls``launches`

- `controls``areas`

- `evidence``controls`

- `control_context``controls`

- `launch_assessment``control_context`

**テーブル定義** 

```sql
CREATE TABLE launches (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(120) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  snapshot_date DATE NOT NULL,
  target_launch_date DATE NOT NULL,
  PRIMARY KEY (id)
)
```

```sql
CREATE TABLE areas (
  id INT NOT NULL AUTO_INCREMENT,
  launch_id INT NOT NULL,
  name VARCHAR(80) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_areas_launch (launch_id)
)
```

```sql
CREATE TABLE controls (
  id INT NOT NULL AUTO_INCREMENT,
  launch_id INT NOT NULL,
  area_id INT NOT NULL,
  code VARCHAR(32) NOT NULL,
  name VARCHAR(180) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  approval_status VARCHAR(24) NOT NULL DEFAULT 'Pending',
  approved_by VARCHAR(120) NULL,
  approval_note VARCHAR(500) NULL,
  PRIMARY KEY (id),
  KEY idx_controls_launch (launch_id),
  KEY idx_controls_area (area_id)
)
```

```sql
CREATE TABLE evidence (
  id INT NOT NULL AUTO_INCREMENT,
  control_id INT NOT NULL,
  result VARCHAR(24) NOT NULL,
  summary VARCHAR(800) NOT NULL,
  reviewed_on DATE NOT NULL,
  document_url VARCHAR(1024) NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_evidence_control (control_id)
)
```

```sql
CREATE VIEW control_context AS
SELECT c.id AS control_id, c.launch_id, c.area_id,
  COALESCE(a.name, 'Unassigned') AS area,
  c.code AS control_code, c.name AS control_name, c.owner_name,
  c.approval_status, c.approved_by, c.approval_note,
  e.result AS evidence_result, e.summary AS evidence_summary,
  e.reviewed_on, e.document_url,
  IF(a.id IS NOT NULL AND e.result = 'Passed'
    AND c.approval_status = 'Approved'
    AND LENGTH(TRIM(COALESCE(c.approved_by, ''))) > 0, 1, 0) AS control_ready,
  IF(a.id IS NULL, 'Area assignment missing',
    IF(e.id IS NULL, 'Evidence missing',
      IF(e.result <> 'Passed', 'Evidence has not passed',
        IF(c.approval_status <> 'Approved', 'Approval pending',
          IF(LENGTH(TRIM(COALESCE(c.approved_by, ''))) = 0,
            'Approver missing', 'Ready'))))) AS blocking_reason
FROM controls c
LEFT JOIN areas a ON a.id = c.area_id AND a.launch_id = c.launch_id
LEFT JOIN evidence e ON e.control_id = c.id
```

```sql
CREATE VIEW launch_assessment AS
SELECT l.id AS launch_id, l.name AS launch_name, l.owner_name,
  l.snapshot_date, l.target_launch_date,
  COUNT(cc.control_id) AS total_controls,
  COALESCE(SUM(cc.control_ready), 0) AS approved_controls,
  COUNT(cc.control_id) - COALESCE(SUM(cc.control_ready), 0) AS pending_controls,
  IF(COUNT(cc.control_id) = 0, 'No controls configured',
    IF(COUNT(cc.control_id) = COALESCE(SUM(cc.control_ready), 0),
      'Ready for launch review', 'Approval pending')) AS readiness
FROM launches l
LEFT JOIN control_context cc ON cc.launch_id = l.id
GROUP BY l.id, l.name, l.owner_name, l.snapshot_date, l.target_launch_date
```

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `control_context` · SQL ビュー

結果の表示: テーブル

- `launch_assessment` · SQL ビュー

結果の表示: テーブル

- `readiness_summary` · 保存済みクエリ

結果の表示: テーブル

- `approvals_by_area` · 保存済みクエリ

結果の表示: チャート

- `launch_blockers` · 保存済みクエリ

結果の表示: テーブル

- `evidence_overview` · 保存済みクエリ

結果の表示: テーブル

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

### `readiness_summary`

```sql
SELECT launch_id, launch_name, readiness,
  approved_controls, pending_controls, total_controls, owner_name, snapshot_date
FROM launch_assessment
ORDER BY launch_id
```

### `approvals_by_area`

```sql
SELECT area,
  SUM(control_ready) AS approved_controls,
  COUNT(*) - SUM(control_ready) AS pending_controls
FROM control_context
WHERE launch_id = 1
GROUP BY area
ORDER BY area
```

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO launches (id, name, owner_name, snapshot_date, target_launch_date) VALUES
  (1, 'Project Horizon', 'Alex Morgan', '2026-12-14', '2026-12-18')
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
