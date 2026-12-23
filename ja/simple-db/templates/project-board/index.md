---
url: https://simpleasyty.com/ja/simple-db/templates/project-board/
language: ja
---

Simple DB

# プロジェクト・タスク管理 — Simple DB

プロジェクトとタスクを関連付け、未完了作業や負荷、ステータスを確認します。

アプリ内の名前: `Project & task board` · テンプレートのバージョン: 2.3.0

## 対象チーム

デリバリーマネージャーとプロジェクトチーム

## 解決する業務上の課題

プロジェクトごとに異なる表を使うと、タスクを比較しにくくなります。タスクをプロジェクトに結び付けることで、共通の集計モデルができます。

## できること

- 未完了タスクとそのプロジェクトを確認できます。

- 進行中の作業をステータス別に集計できます。

- 付属データを自分たちの業務フローに合わせて変更できます。

## 含まれるテーブルとデータモデル

- `projects`

- `tasks`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `tasks``projects`

**テーブル定義** 

```sql
CREATE TABLE projects (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Active',
  owner_name VARCHAR(255) NULL,
  start_date DATE NULL,
  target_date DATE NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_projects_status (status)
)
```

```sql
CREATE TABLE tasks (
  id INT NOT NULL AUTO_INCREMENT,
  project_id INT NOT NULL,
  title VARCHAR(255) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Todo',
  assignee_name VARCHAR(255) NULL,
  due_date DATE NULL,
  story_points INT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_tasks_project (project_id),
  KEY idx_tasks_status (status)
)
```

```sql
CREATE VIEW open_tasks AS
SELECT t.id, p.name AS project_name, t.title, t.status, t.assignee_name, t.due_date, t.story_points
FROM tasks t
JOIN projects p ON p.id = t.project_id
WHERE t.status <> 'Done'
```

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `open_tasks` · SQL ビュー

結果の表示: カード

- `tasks_by_status` · 保存済みクエリ

結果の表示: 指標, チャート

- `tasks_by_project` · 保存済みクエリ

結果の表示: 指標, チャート

- `wip_metrics` · 保存済みクエリ

結果の表示: 指標

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

### `tasks_by_status`

```sql
SELECT status, COUNT(*) AS task_count
FROM tasks
GROUP BY status
ORDER BY FIELD(status, 'Todo', 'Doing', 'Blocked', 'Done')
```

### `tasks_by_project`

```sql
SELECT
  p.name AS project_name,
  COUNT(t.id) AS task_count,
  COALESCE(SUM(t.story_points), 0) AS story_points
FROM projects p
LEFT JOIN tasks t ON t.project_id = p.id
GROUP BY p.id, p.name
ORDER BY task_count DESC, p.name
```

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO projects (id, name, status, owner_name, start_date, target_date) VALUES
  (1, 'Website relaunch', 'Active', 'Elena Soto', '2026-09-01', '2026-11-30'),
  (2, 'Q4 billing upgrade', 'Active', 'Priya Shah', '2026-10-01', '2026-12-15'),
  (3, 'Office move', 'Done', 'Lily Chen', '2026-05-01', '2026-07-01'),
  (4, 'Mobile app v2', 'Active', 'Omar Hassan', '2026-08-15', '2027-01-31'),
  (5, 'Data platform migration', 'On hold', 'Noah Kim', '2026-07-01', '2026-12-31')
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
