---
url: https://simpleasyty.com/ja/compare/simple-db-vs-confluence-databases/
language: ja
---

Simple DB

# Simple DB と Confluence 標準データベースの比較

SQL ワークスペースと、Confluence 標準のデータベースレコード・保存済みビューを比較します。

## 適切なツールを選ぶ

明示的なテーブル、SQL の結合、再利用するクエリには Simple DB を検討できます。コンテンツツリー内でレコードとビューを管理したい場合は、別の SQL 作業画面を持たない標準データベースが適しています。

## 機能

この比較は Confluence Cloud を対象としています。機能や商用条件は変化するため、利用する版について出典を確認してください。

| 比較項目 | Simple DB | Confluence Databases |
| --- | --- | --- |
| 主な操作 | SQL Studio、テーブル、クエリ、SQL ビュー | 標準データベースのレコードとビュー |
| 結果の再利用 | 保存済み結果表示とページマクロ | データベースのビューと共有レコード |
| アクセスモデル | アプリとオブジェクトの権限およびページの条件 | Confluence のスペースとコンテンツのアクセス |

- [公式の出典 1](https://support.atlassian.com/confluence-cloud/docs/get-started-with-confluence-databases/)

- [公式の出典 2](https://support.atlassian.com/confluence-cloud/docs/database-views/)

## 構成・セキュリティ・保持

Simple DB はリレーショナルデータに Forge SQL、補助データに Forge KVS を使い、アプリ、オブジェクト、ページのアクセスを確認します。標準データベースは Confluence のアクセスモデルを利用するため、スペースとコンテンツの権限を確認してください。保存経路ごとの地域と削除の条件も確認します。

- [SQL Studio を使う](https://simpleasyty.com/ja/simple-db/docs/sql-studio/)

- [アクセスと共有](https://simpleasyty.com/ja/simple-db/docs/access/)

- [再利用する結果ビューを作成・管理する](https://simpleasyty.com/ja/simple-db/docs/result-views/)

- [データ所在地](https://simpleasyty.com/ja/simple-db/docs/data-residency/)

- [Forge での保存](https://simpleasyty.com/ja/simple-db/docs/forge-storage/)

[セキュリティと Trust Center](https://simpleasyty.com/ja/trust-center/privacy/)

## 制限と判断のポイント

Simple DB は Confluence 標準データベースのエディターではなく、標準データベースとの自動同期も行いません。選択前に結果表示の利用条件と Forge SQL の制限を確認してください。

## 料金とライセンス

Simple DB: 無料アプリ.

[料金とライセンス](https://simpleasyty.com/ja/pricing/)

## 出典

最終確認日: 2026年12月6日

- [Atlassian — Confluence データベース](https://support.atlassian.com/confluence-cloud/docs/get-started-with-confluence-databases/)

- [Atlassian — データベースのビュー](https://support.atlassian.com/confluence-cloud/docs/database-views/)

## Simple DB

[Atlassian Marketplace で見る](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Marketplace のレビューを読む・書く](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

すべての利用者からのフィードバックを歓迎します。レビューは任意で、サポートや報酬とは関係ありません。

[サポートへの連絡・フィードバック](https://simpleasyty.com/ja/support/)
