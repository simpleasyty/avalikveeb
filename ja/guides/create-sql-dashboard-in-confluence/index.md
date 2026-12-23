---
url: https://simpleasyty.com/ja/guides/create-sql-dashboard-in-confluence/
language: ja
---

Simple DB

# Confluence で最初の SQL ダッシュボードを作る

本番データにつなぐ前に、4 件の練習タスクから始めます。インストール先に小さなテーブルを作り、結果がわかる SELECT でパラメーター、保存済みビュー、ページマクロを学びます。guide_tasks が存在する場合は、全手順で別の練習用テーブル名を使ってください。

使い始める  25 分の実践目安

## このガイドで作るもの

status を Open にすると Alpha が 8 時間、Gamma が 3 時間で表示される再利用可能なタスククエリを公開します。

## 始める前に

- Simple DB for Confluence がインストールされ、SQL Studio にアクセスできること。

- 練習テーブルの作成、クエリ保存、テストページ編集の権限。対象読者にはソースの Read 権限も必要です。

## 具体例

status を Open にして実行する SELECT

```sql
SELECT task, team, hours
FROM guide_tasks
WHERE status = :status
ORDER BY hours DESC;
```

1

## 小さな練習データを作る

Apps → Simple DB から SQL Studio を開き、下の CREATE と INSERT を別々に 1 回ずつ実行します。インストール先に guide_tasks と 4 レコードが作られます。既存テーブルがあれば別名を一貫して使います。INSERT を繰り返すと主キーが重複します。

```sql
CREATE TABLE guide_tasks (
  task VARCHAR(80) NOT NULL PRIMARY KEY,
  team VARCHAR(40) NOT NULL,
  status VARCHAR(20) NOT NULL,
  hours INT NOT NULL
);

INSERT INTO guide_tasks (task, team, status, hours)
VALUES ('Alpha', 'Platform', 'Open', 8),
       ('Beta', 'Platform', 'Done', 5),
       ('Gamma', 'Support', 'Open', 3),
       ('Delta', 'Support', 'Done', 0);
```

2

## クエリの対象を確認する

上の具体例の SELECT を :status = Open で実行すると、Alpha と Gamma が時間順で表示されます。Done で再実行すると Beta と Delta です。SQL パラメーターは実行時のデータベース選択を変えますが、ビューの検索とフィルターは読み込み済みの行を絞り込むだけです。

3

## クエリと表示を保存する

SQL の :status を残したまま名前を付けて保存します。Table ビューで列と閲覧者向けの操作を設定し、適用します。複数マクロで再利用する場合は、ビューをソースに保存します。

4

## 保存したソースを埋め込む

Confluence ページへ Simple DB マクロを追加し、保存済みクエリを選びます。最初は status を固定の Open とし、保存した Table ビューを選びます。プレビューを確認してマクロを保存し、ページを公開します。

5

## 閲覧者が変更できる範囲を決める

ブロックマクロでは、対応するパラメーターを閲覧者に公開して別の値で再実行できます。定義済みレポートなら固定値を使います。インライン値マクロでは閲覧者用パラメーターを公開できません。ビューのフィルターも別に試してローカルな動作を確認します。

6

## 実データに置き換える

流れを確認したら、実テーブルと明示的な選択列に変更します。読者アカウントでアプリとソースの権限を確認してください。Confluence と Jira のインストールは別データベースであり、一方で保存したクエリが他方へデータを共有することはありません。

## 結果を確認する

- Open は Alpha（8）と Gamma（3）、Done は Beta（5）と Delta（0）です。

- 固定 Open の公開マクロと Studio の結果が一致します。

- ローカルな表示フィルターが SQL や他の閲覧者の保存済み条件を変更しません。

## 期待した結果にならない場合

### パラメーターが不足している

SQL の :status を残し、パラメーターパネルかマクロ設定で値を渡します。通常の文字列リテラルの引用符は外さないでください。

### 作者は見えるが読者は見えない

読者のアプリ・ソース Read 権限を確認します。通常のマクロ公開はデータベース権限を付与しません。

## ドキュメントで詳しく確認

- [SQL エディター](https://simpleasyty.com/ja/simple-db/docs/sql-editor/)

- [名前付きパラメーター](https://simpleasyty.com/ja/simple-db/docs/sql-parameters/)

- [保存済みビュー](https://simpleasyty.com/ja/simple-db/docs/result-views/)

- [ページマクロ](https://simpleasyty.com/ja/simple-db/docs/macros/)

## この手順についての質問

**この例はデータベースへデータを作りますか？** 

はい。最初の手順で guide_tasks と 4 件を作ります。既存テーブルがあれば別の練習名を使い、各準備文は 1 回だけ実行します。
