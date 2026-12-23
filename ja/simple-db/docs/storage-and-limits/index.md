---
url: https://simpleasyty.com/ja/simple-db/docs/storage-and-limits/
language: ja
---

はじめに

# データベースの信頼性と SQL の制限

Atlassian が管理するデータベースの分離、バックアップ、インストールごとの上限を確認します。

## Atlassian が管理するデータベース

Forge はアプリのインストールごとに専用のデータベースを提供します。Atlassian が基盤と定期的なバックアップを管理します。このバックアップは Simple DB のセルフサービス復元機能ではなく、CSV でデータベース全体を復元できるという保証でもありません。

## インストールごとの容量

Atlassian の現在の仕様では、本番インストールあたり 200 テーブル、保存データ 1 GiB です。アプリ内部のテーブルも含めたプラットフォーム全体の上限です。リクエストは 1 MiB、応答は 4 MiB に制限されます。大きなインポートの前に最新の Forge SQL リファレンスを確認してください。

## SQL エンジンに合わせて設計する

互換性のある MySQL/TiDB SQL を使用し、文を個別に実行します。JOIN は対応していますが、外部キーとトランザクション制御には対応していません。各文は独立して確定します。大きな処理を小さなバッチに分け、失敗した文を確認してから再試行してください。

## 関連ガイド

- [**データ所在地** アプリデータの保存先、管理者が確認できる項目、別途評価が必要な範囲を把握します。](https://simpleasyty.com/ja/simple-db/docs/data-residency/)

- [**Forge での保存** Simple DB が Forge SQL、Forge KVS、ブラウザーに保存するものと、ページマクロやエクスポートに含まれるものを確認します。](https://simpleasyty.com/ja/simple-db/docs/forge-storage/)

- [**SQL とデータのインポート・エクスポート** 互換性のある SQL スクリプトを Studio に読み込み、SQL テキストやクエリ結果を出力します。](https://simpleasyty.com/ja/simple-db/docs/sql-import-export/)

- [**バックグラウンド処理** 長い SQL 実行やテンプレート処理をバックグラウンドで進めながら作業を続けます。](https://simpleasyty.com/ja/simple-db/docs/processes/)

- [**データベースオブジェクトへのアクセスを管理** テーブル、ビュー、クエリ、プロジェクトの読み取りと変更を管理します。](https://simpleasyty.com/ja/simple-db/docs/access-control/)

[Atlassian 公式ドキュメント](https://developer.atlassian.com/platform/forge/storage-reference/sql/)
