---
url: https://simpleasyty.com/ja/simple-db/docs/table-properties/
language: ja
---

SQL STUDIO とカタログ

# テーブルのプロパティを確認・変更する

General、Columns、Constraints、Indexes、DDL、Restrictions と必要な権限を確認します。

## Properties を開く

SQL Studio でテーブルを開き、Properties を選びます。Data は行、Properties はカタログとスキーマの詳細を表示します。General では名前、種類、列数、主キー、インデックス数、自分の権限を確認できます。説明の変更には Write が必要です。

Open as SQL は、リレーションを参照する SELECT の別タブを作成します。CREATE 定義を開く操作ではありません。定義は DDL で確認します。

## Columns の一覧を読む

Columns は Column、Type、Nullable、Key、Default、Extra を表示します。型の長さ・精度、NULL を許可する YES/NO、PRI や MUL などのエンジンのキー表示を確認します。PRI は主キー列を示します。完全なインデックス定義は Indexes で確認してください。Extra には auto_increment が表示される場合があります。ダッシュはそのセルの値が報告されていないことを示します。

## 列を追加・変更・削除する

物理テーブルのスキーマ変更には、そのテーブルの Admin が必要です。Add column または列の操作メニューを使います。名前、型、型に応じた長さ・精度・スケールや ENUM 値、既定値、NULL 許可、利用可能な主キー・自動採番を設定します。組み合わせは検証されます。Drop column は確認後に列の保存値を削除するため、依存するクエリを先に確認してください。

## 制約とインデックス

Constraints は PRIMARY KEY と UNIQUE の読み取り専用一覧です。定義は Indexes で管理します。インデックスの名前、種類、順序付きの列が表示され、Admin には利用可能な Add index、Edit、Drop index、Drop primary key が表示されます。

複数列のインデックスを設定できます。編集はトランザクションなしで DROP の後に ADD を実行します。置き換えが失敗すると元のインデックスが削除済みの場合があるため、現在の定義を確認してから再試行します。

## DDL、SQL ビュー、保存済みクエリ

DDL は読み取り専用の定義と Copy DDL を提供します。テーブルの構造を再作成するための定義で、行のバックアップではありません。SQL ビューは列と、エンジンが返す場合は CREATE VIEW を表示します。テーブル列の編集、Constraints、Indexes はありません。

保存済みクエリには General、Result views、Restrictions、SQL preview があります。SQL ビュー、保存済みクエリ、結果ビューのプリセットは別のものです。

## 権限と再利用する表示

Read は確認、Write は対応する説明や保存済み結果ビューの変更、Admin はスキーマと Restrictions の管理を許可します。Result views は表示を管理し、SQL 列の型は変更しません。アプリと Confluence ページへのアクセスも別途必要です。
