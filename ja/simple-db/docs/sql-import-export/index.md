---
url: https://simpleasyty.com/ja/simple-db/docs/sql-import-export/
language: ja
---

はじめに

# SQL とデータのインポート・エクスポート

互換性のある SQL スクリプトを Studio に読み込み、SQL テキストやクエリ結果を出力します。

## SQL ファイルを読み込む

SQL エディターで Import SQL を選び、.sql ファイルを指定します。内容はエディターのテキストを置き換えますが、読み込みだけでは実行されません。Run の前に文、参照オブジェクト、権限を確認してください。

## 他のデータベースから移行する

元のデータベースから互換性のある CREATE TABLE と INSERT 文を出力します。Forge SQL の MySQL/TiDB 方言に合わせ、少量のデータで先に試してください。非対応の外部キー、トランザクション制御、データベース選択、製品固有の構文を取り除きます。これはスクリプトによる移行であり、ライブ接続や任意のダンプの自動変換ではありません。

## 移行を実行して確認する

確認した文を順番に実行します。各文は独立して確定するため、後のエラーで前の変更は元に戻りません。長い複数文の実行ではバックグラウンド処理を使用し、Processes で文ごとの結果を確認します。移行したテーブルをクエリし、行数と値を検証してください。

## SQL またはテーブルの結果を出力する

Export SQL は現在のエディター内容を .sql ファイルに保存し、完全なデータベースダンプは作成しません。テーブルのデータはクエリで取得し、結果の Export CSV で出力します。CSV は結果の行を含みますが、テーブル定義、権限、完全に復元可能なデータベースは含みません。

## 関連ガイド

- [**データ所在地** アプリデータの保存先、管理者が確認できる項目、別途評価が必要な範囲を把握します。](https://simpleasyty.com/ja/simple-db/docs/data-residency/)

- [**Forge での保存** Simple DB が Forge SQL、Forge KVS、ブラウザーに保存するものと、ページマクロやエクスポートに含まれるものを確認します。](https://simpleasyty.com/ja/simple-db/docs/forge-storage/)

- [**データベースの信頼性と SQL の制限** Atlassian が管理するデータベースの分離、バックアップ、インストールごとの上限を確認します。](https://simpleasyty.com/ja/simple-db/docs/storage-and-limits/)

- [**バックグラウンド処理** 長い SQL 実行やテンプレート処理をバックグラウンドで進めながら作業を続けます。](https://simpleasyty.com/ja/simple-db/docs/processes/)

- [**データベースオブジェクトへのアクセスを管理** テーブル、ビュー、クエリ、プロジェクトの読み取りと変更を管理します。](https://simpleasyty.com/ja/simple-db/docs/access-control/)
