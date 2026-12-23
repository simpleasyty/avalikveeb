---
url: https://simpleasyty.com/ja/simple-db/templates/team-directory/
language: ja
---

Simple DB

# チーム名簿 — Simple DB

メンバー、チーム、所属情報を関連付け、Confluence 内で検索できる名簿を作成します。

アプリ内の名前: `Team directory` · テンプレートのバージョン: 1.9.0

## 対象チーム

人事業務とチームリーダー

## 解決する業務上の課題

一枚の従業員一覧では複数チームへの所属を表現しにくくなります。所属を独立したテーブルにすると、人とチームの情報を再利用できます。

## できること

- チーム別の名簿を確認できます。

- 勤務地別・チーム別の人数を集計できます。

- メンバー情報と所属情報を別々に管理できます。

## 含まれるテーブルとデータモデル

- `people`

- `teams`

- `team_members`

テンプレートのクエリが利用する論理的な関連です。Forge SQL は外部キー制約を強制しません。

- `teams``people`

- `team_members``teams`

- `team_members``people`

**テーブル定義** 

```sql
CREATE TABLE people (
  id INT NOT NULL AUTO_INCREMENT,
  full_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL,
  role_title VARCHAR(128) NULL,
  location VARCHAR(128) NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Active',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_people_email (email),
  KEY idx_people_name (full_name),
  KEY idx_people_location (location)
)
```

```sql
CREATE TABLE teams (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  lead_person_id INT NULL,
  description VARCHAR(512) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_teams_name (name),
  KEY idx_teams_lead (lead_person_id)
)
```

```sql
CREATE TABLE team_members (
  id INT NOT NULL AUTO_INCREMENT,
  team_id INT NOT NULL,
  person_id INT NOT NULL,
  is_lead TINYINT(1) NOT NULL DEFAULT 0,
  joined_at DATE NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_team_person (team_id, person_id),
  KEY idx_tm_person (person_id)
)
```

```sql
CREATE VIEW roster_by_team AS
SELECT t.name AS team_name, p.full_name, p.role_title, p.location, p.status, tm.is_lead
FROM team_members tm
JOIN teams t ON t.id = tm.team_id
JOIN people p ON p.id = tm.person_id
```

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `roster_by_team` · SQL ビュー

結果の表示: カード, テーブル

- `headcount_by_location` · 保存済みクエリ

結果の表示: 指標, チャート

- `headcount_by_team` · 保存済みクエリ

結果の表示: 指標, チャート

- `active_headcount` · 保存済みクエリ

結果の表示: 指標, インライン値

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

### `headcount_by_location`

```sql
SELECT
  location,
  COUNT(*) AS headcount
FROM people
GROUP BY location
ORDER BY headcount DESC, location
```

### `headcount_by_team`

```sql
SELECT
  t.name AS team_name,
  COUNT(DISTINCT tm.person_id) AS headcount
FROM teams t
LEFT JOIN team_members tm ON tm.team_id = t.id
GROUP BY t.id, t.name
ORDER BY headcount DESC, t.name
```

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO people (id, full_name, email, role_title, location, status) VALUES
  (1, 'Priya Shah', 'priya@example.com', 'Engineering Manager', 'Remote', 'Active'),
  (2, 'Noah Kim', 'noah@example.com', 'Senior Engineer', 'Berlin', 'Active'),
  (3, 'Elena Soto', 'elena@example.com', 'Product Manager', 'Madrid', 'Active'),
  (4, 'Omar Hassan', 'omar@example.com', 'Product Designer', 'Remote', 'Active'),
  (5, 'Lily Chen', 'lily@example.com', 'People Partner', 'Singapore', 'Active'),
  (6, 'Marcus Reed', 'marcus@example.com', 'Staff Engineer', 'NYC', 'Active'),
  (7, 'Sofia Alvarez', 'sofia@example.com', 'Growth Marketer', 'Madrid', 'Active'),
  (8, 'Jonas Weber', 'jonas@example.com', 'Data Analyst', 'Berlin', 'On leave'),
  (9, 'Aisha Rahman', 'aisha@example.com', 'Data Scientist', 'Singapore', 'Active'),
  (10, 'Tom Becker', 'tom@example.com', 'Software Engineer', 'Berlin', 'Active'),
  (11, 'Grace Liu', 'grace@example.com', 'Design Lead', 'NYC', 'Active'),
  (12, 'Diego Ruiz', 'diego@example.com', 'Technical Recruiter', 'Madrid', 'On leave'),
  (13, 'Hannah Park', 'hannah@example.com', 'Sales Engineer', 'NYC', 'Active'),
  (14, 'Ravi Menon', 'ravi@example.com', 'Software Engineer', 'Singapore', 'Active')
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
