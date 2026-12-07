---
url: https://simpleasyty.com/ja/simple-db/docs/data-residency/
language: ja
---

保存とプライバシー

# データ所在地

アプリデータの保存先、管理者が確認できる項目、別途評価が必要な範囲を把握します。

## データベースは Atlassian のインフラに保存

Simple DB はリレーショナルデータに Forge SQL、補助レコードに Forge KVS を使用します。Simpleasyty がホストする別のデータベースは不要です。Confluence と Jira の各インストールにはそれぞれ専用のデータベースがあります。

## データ所在地設定の対象

Forge は SQL と KVS を含む永続ホストストレージのデータ所在地に対応しています。対象アプリでは Atlassian がホスティング、固定、移行を管理します。Simple DB にテーブル単位のリージョン選択はありません。

- [Atlassian：Forge のデータ所在地](https://developer.atlassian.com/platform/forge/data-residency/)

## 管理者の確認リスト

データ所在地の判断を記録する前に、Atlassian Administration で実際のインストールを確認してください。

- Confluence サイトのデータ所在地を確認します。

- ホスト製品に加えて Simple DB のアプリステータスを確認します。選択した所在地への対象アプリデータの固定は PINNED で確認します。

- 所在地の移動前にアプリステータスと Atlassian の最新の移行案内を確認し、移動後に再確認します。

- サイト、アプリ、選択した所在地、確認日を記録します。ステータスが不明な場合はサポートにお問い合わせください。

## 保存先と実行場所の違い

データ所在地は対象となる保存データに関するものです。Atlassian は信頼性などのプラットフォーム要件のため、Forge の呼び出しがホスト製品の所在地外で実行される場合があると説明しています。PINNED はすべての処理が単一リージョン内だけで実行されるという保証ではありません。

- [Atlassian：Forge のデータ所在地](https://developer.atlassian.com/platform/forge/data-residency/)

## エクスポートと分析は別途確認

ダウンロードした CSV と SQL ファイルは端末や選択した保存先に置かれ、Forge ホストストレージの管理外になります。アプリは SQL データベースとは別に Amplitude 分析接続も宣言しています。プライバシーポリシーと組織の利用規則を確認してください。

- [プライバシーポリシー](https://simpleasyty.com/ja/trust-center/privacy/)

## 関連ガイド

- [**Forge での保存** Simple DB が Forge SQL、Forge KVS、ブラウザーに保存するものと、ページマクロやエクスポートに含まれるものを確認します。](https://simpleasyty.com/ja/simple-db/docs/forge-storage/)

- [**データベースの信頼性と SQL の制限** Atlassian が管理するデータベースの分離、バックアップ、インストールごとの上限を確認します。](https://simpleasyty.com/ja/simple-db/docs/storage-and-limits/)

- [**SQL とデータのインポート・エクスポート** 互換性のある SQL スクリプトを Studio に読み込み、SQL テキストやクエリ結果を出力します。](https://simpleasyty.com/ja/simple-db/docs/sql-import-export/)

- [**バックグラウンド処理** 長い SQL 実行やテンプレート処理をバックグラウンドで進めながら作業を続けます。](https://simpleasyty.com/ja/simple-db/docs/processes/)

- [**データベースオブジェクトへのアクセスを管理** テーブル、ビュー、クエリ、プロジェクトの読み取りと変更を管理します。](https://simpleasyty.com/ja/simple-db/docs/access-control/)

[Atlassian 公式ドキュメント](https://developer.atlassian.com/platform/forge/data-residency/)
