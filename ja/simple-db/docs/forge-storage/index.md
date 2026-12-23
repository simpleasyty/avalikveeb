---
url: https://simpleasyty.com/ja/simple-db/docs/forge-storage/
language: ja
---

保存とプライバシー

# Forge での保存

Simple DB が Forge SQL、Forge KVS、ブラウザーに保存するものと、ページマクロやエクスポートに含まれるものを確認します。

## 2つのストレージ、1つのワークスペース

SQL Studio とページマクロは同じインストールのデータを使用します。Forge SQL はリレーショナルデータベース、Forge KVS はカタログと補助レコードを保存します。結果ビューの選択は表示を変更する操作であり、ストレージエンジンは変わりません。

## データと保存先の対応

データの取り扱いを確認するときやインポートを計画するときに参照してください。

| データ | 保存先 | 用途 |
| --- | --- | --- |
| SQL テーブル、ビュー、行 | Forge SQL | Studio とマクロからクエリするリレーショナルデータ。 |
| 保存済みクエリ、プロジェクト、結果ビュー設定 | Forge KVS | カタログレコードと再利用可能な表示設定。 |
| 権限とバックグラウンド処理 | Forge KVS | オブジェクトのアクセス設定、待機中の処理、進捗記録。 |
| バックグラウンド SQL アップロードのパーツ | Forge KVS | インポート処理が使用する一時的な SQL 内容。 |
| マクロ設定 | Confluence ページ | ソース参照、パラメーター、表示設定。データベースのコピーではありません。 |
| ワークスペースの状態 | ブラウザーストレージ | 開いたタブ、SQL の下書き、UI の状態。読み込み済みの結果セットは永続化しません。 |
| CSV・SQL ダウンロード | 選択した保存先 | Forge ストレージの外で管理するファイル。 |

## インストールごとに独立したデータベース

Confluence と Jira のインストールはデータベースを共有しません。別サイトへのインストールでテーブルがコピーされることもありません。マクロは同じインストール内のソースを参照するため、ページのコピーはデータベース移行にはなりません。

## SQL インポート時の保存

バックグラウンドインポートでは SQL アップロードのパーツを Forge KVS に一時保存してから、Forge SQL でステートメントを実行します。進捗は影響を受ける行とは別に記録します。アップロードが100%になっても SQL の実行完了を意味しません。エラーで停止した場合、それ以前に成功したステートメントはコミット済みのままです。

## エクスポートに含まれるもの

CSV はクエリ結果の書き出しであり、復元可能なデータベースではありません。Export SQL はエディターテキスト、Copy DDL は行を含まないスキーマ定義を出力します。復旧を計画するときは構造、データ、補助設定をそれぞれ考慮してください。マクロや保存済み結果ビューはバックアップではありません。

## アクセス・所在地・容量の確認

ページの共有とソースへのアクセス許可は別の判断です。列を非表示にしても選択されたデータは保護されません。所在地はデータ所在地ガイド、権限はアクセス制御ガイド、インストールの制限と測定結果は容量とパフォーマンスのガイドを参照してください。

- [データ所在地](https://simpleasyty.com/ja/simple-db/docs/data-residency/)

- [アクセス制御](https://simpleasyty.com/ja/simple-db/docs/access-control/)

- [容量とパフォーマンス](https://simpleasyty.com/ja/simple-db/docs/capacity-and-performance/)

## 関連ガイド

- [**データ所在地** アプリデータの保存先、管理者が確認できる項目、別途評価が必要な範囲を把握します。](https://simpleasyty.com/ja/simple-db/docs/data-residency/)

- [**データベースの信頼性と SQL の制限** Atlassian が管理するデータベースの分離、バックアップ、インストールごとの上限を確認します。](https://simpleasyty.com/ja/simple-db/docs/storage-and-limits/)

- [**SQL とデータのインポート・エクスポート** 互換性のある SQL スクリプトを Studio に読み込み、SQL テキストやクエリ結果を出力します。](https://simpleasyty.com/ja/simple-db/docs/sql-import-export/)

- [**バックグラウンド処理** 長い SQL 実行やテンプレート処理をバックグラウンドで進めながら作業を続けます。](https://simpleasyty.com/ja/simple-db/docs/processes/)

- [**データベースオブジェクトへのアクセスを管理** テーブル、ビュー、クエリ、プロジェクトの読み取りと変更を管理します。](https://simpleasyty.com/ja/simple-db/docs/access-control/)

[Atlassian 公式ドキュメント](https://developer.atlassian.com/platform/forge/storage-reference/sql/)
