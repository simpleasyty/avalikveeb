---
url: https://simpleasyty.com/ja/simple-db/templates/confluence-comments/
language: ja
---

Simple DB

# Confluence コメントシステム — Simple DB

ページとスペースの識別子に関連付けた独自の SQL コメントデータを確認します。

アプリ内の名前: `Confluence comment system` · テンプレートのバージョン: 1.8.0

## 対象チーム

ページに関連する独自データ処理を作るチーム

## 解決する業務上の課題

独自の業務フローでは、ページにひも付くメモを SQL で検索したい場合があります。このテンプレートは独自のコメントを保存し、Confluence 標準コメントの取り込みや同期は行いません。

## できること

- 最近の独自コメントを確認できます。

- ページ別・スペース別の件数を集計できます。

- 付属のパラメーター付きクエリ例を再利用できます。

## 含まれるテーブルとデータモデル

- `comments`

このテンプレートは単一テーブルを使用するため、テーブル間の関連はありません。

**テーブル定義** 

```sql
CREATE TABLE comments (
  id INT NOT NULL AUTO_INCREMENT,
  title VARCHAR(255) NOT NULL,
  body TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  space_id VARCHAR(64) NOT NULL,
  page_id VARCHAR(64) NOT NULL,
  user_id VARCHAR(128) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_comments_page (page_id),
  KEY idx_comments_space (space_id)
)
```

```sql
CREATE VIEW recent_comments AS
SELECT
  id,
  title,
  body,
  LEFT(body, 120) AS snippet,
  created_at,
  space_id,
  page_id,
  user_id
FROM comments
```

## 含まれるビューとクエリ

結果の表示形式は、サイトで有効な機能と権限によって利用条件が異なります。

- `recent_comments` · SQL ビュー

結果の表示: カード, テーブル

- `add_comment` · 保存済みクエリ

結果の表示: ステータス

- `comments_by_page` · 保存済みクエリ

結果の表示: カード, テーブル

- `comments_by_space` · 保存済みクエリ

結果の表示: カード, テーブル

- `comment_count_for_page` · 保存済みクエリ

結果の表示: 指標, インライン値

- `comments_per_space` · 保存済みクエリ

結果の表示: 指標, チャート

## SQL の例

公開テンプレートのクエリを使用しています。インストール時に、選択した接頭辞がオブジェクト名に適用されます。パラメーター付きクエリには Simple DB で値を指定してください。

### `comments_by_page`

```sql
SELECT id, title, body, created_at, user_id
FROM comments
WHERE page_id = :page_id
ORDER BY created_at DESC
```

### `comments_by_space`

```sql
SELECT id, title, body, created_at, page_id, user_id
FROM comments
WHERE space_id = :space_id
ORDER BY created_at DESC
```

## 架空のサンプルデータ

次の INSERT はテンプレートのサンプルデータです。名前、連絡先、取引の値は架空です。商品カタログの価格はサンプルレコードであり、Simpleasyty の料金ではありません。

**架空のサンプルデータ** 

```sql
INSERT INTO comments (id, title, body, created_at, space_id, page_id, user_id) VALUES
  (1, 'Kickoff note', 'Looks good for the pilot — please confirm owners before Friday.', '2026-09-01 09:15:00', 'space-demo', 'page-home', 'user-ada'),
  (2, 'Follow-up', 'Added acceptance criteria in the checklist section.', '2026-09-02 14:40:00', 'space-demo', 'page-home', 'user-linus'),
  (3, 'Space-wide tip', 'Use macros with context bindings so filters stay automatic.', '2026-09-03 11:05:00', 'space-demo', 'page-guide', 'user-ada'),
  (4, 'Question on scope', 'Does the pilot include the EU region, or only US for now?', '2026-09-08 16:20:00', 'space-demo', 'page-guide', 'user-grace'),
  (5, 'Sprint recap', 'Shipped the importer and fixed three edge cases in date parsing. Next up: bulk edit and a clearer error banner when a row fails validation.', '2026-09-10 10:00:00', 'space-eng', 'page-sprint-42', 'user-linus'),
  (6, 'Rollback plan', 'Documented the rollback steps — please review before the release window.', '2026-09-12 08:30:00', 'space-eng', 'page-release', 'user-grace'),
  (7, 'Perf idea', 'Caching the schema lookup cut cold-start time noticeably in staging.', '2026-09-15 13:10:00', 'space-eng', 'page-sprint-42', 'user-ada'),
  (8, 'Roadmap feedback', 'Customers keep asking for a calendar view — worth a spike next quarter.', '2026-09-17 15:45:00', 'space-product', 'page-roadmap', 'user-hopper'),
  (9, 'Launch checklist', 'Legal sign-off is done — waiting on final pricing copy.', '2026-09-20 09:00:00', 'space-product', 'page-launch', 'user-grace'),
  (10, 'Research link', 'Interview notes are in the research folder — five themes stood out.', '2026-09-22 12:25:00', 'space-product', 'page-roadmap', 'user-linus')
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
