---
url: https://simpleasyty.com/ja/solutions/sql-database-for-confluence/
language: ja
---

Simple DB

# Confluence の SQL・リレーショナルデータベース

Atlassian Forge SQL にテーブルを作成し、Simple DB で再利用できるクエリ結果を共有します。

## 解決する業務上の課題

ページの表は一覧に適しています。同じ顧客、商品、プロジェクトを多数のレコードから参照し、一貫した方法で検索したい場合には、リレーショナルモデルが役立ちます。

## 業務フローの例

- Product catalog または Regional sales で主キーと論理的な関連を確認します。Forge SQL は外部キー制約を強制しません。

- Studio で SELECT や JOIN を確認し、クエリまたは SQL ビューを保存します。実際のオブジェクト名とインストール時の接頭辞を確認してください。

- 表示形式を選び、共有前にアプリ、オブジェクト、ページのアクセスを設定します。Forge SQL のステートメントとリソースの制限に従って SQL を検証します。

## 制限と判断のポイント

Confluence と Jira は別々のデータベースを使用します。ビュー、マクロ、結果の編集にはそれぞれ権限と条件があります。ページの公開範囲だけでデータベースの権限が決まるとは考えないでください。

## Simple DB テンプレート

- [地域別売上と VAT](https://simpleasyty.com/ja/simple-db/templates/regional-sales/)

- [商品カタログ](https://simpleasyty.com/ja/simple-db/templates/product-catalog/)

## 関連ドキュメント

- [SQL Studio を使う](https://simpleasyty.com/ja/simple-db/docs/sql-studio/)

- [テーブル、ビュー、クエリ](https://simpleasyty.com/ja/simple-db/docs/database-objects/)

- [アクセスと共有](https://simpleasyty.com/ja/simple-db/docs/access/)

- [データベースの信頼性と SQL の制限](https://simpleasyty.com/ja/simple-db/docs/storage-and-limits/)

## Simple DB

[Atlassian Marketplace で見る](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Marketplace のレビューを読む・書く](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

すべての利用者からのフィードバックを歓迎します。レビューは任意で、サポートや報酬とは関係ありません。

[サポートへの連絡・フィードバック](https://simpleasyty.com/ja/support/)
