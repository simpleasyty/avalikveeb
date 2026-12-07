---
url: https://simpleasyty.com/ja/compare/
language: ja
---

機能の概要

# 選択を左右する機能を比較する

テーブル、データソース、レポートの進め方を決める前に、各ワークフローを比較します。

テーブルデータの保存先

## Simple Table ごとに保存先を選択

貼り付け・アップロードした行は、ページ本文、ページ添付ファイル、Forge に保存できます。ネイティブテーブル、ライブ URL、Join はそれぞれの保存方法を使います。

| 機能 | Simple Tables | Table Filter | Advanced Tables |
| --- | --- | --- | --- |
| Confluence ネイティブテーブル | はい — その場で拡張 | はい | はい |
| CSV、JSON、Excel のインポート | CSV、JSON、XLS/XLSX | CSV、JSON、Excel | CSV、JSON、Excel |
| Page Properties と Confluence Content | はい | Page Properties Report | 未確認 |
| [同じページの Simple Tables を結合](https://simpleasyty.com/ja/simple-tables/docs/join-tables/) | INNER / LEFT join | 提供元の資料を確認 | 提供元の資料を確認 |
| 検索と並べ替え | はい | はい | はい |
| [列フィルターとグループ化した条件](https://simpleasyty.com/ja/simple-tables/docs/filters/) | 型別フィルターと AND/OR グループ | 列フィルター | 列フィルター |
| 複数レベルのグループ化 | はい | 未確認 | はい |
| グループ・フッター集計 | はい | 集計 | グループ集計 |
| 計算列と数式 | はい | 数式と変換 | テーブル計算 |
| ピボットテーブル | はい | はい | 未確認 |
| 列の非表示・名前変更 | はい | はい | はい |
| CSV と XLSX のダウンロード | はい | 複数形式 | CSV |
| 保存とセキュリティ |  |  |  |
| [テーブルごとにページ・添付ファイル・Forge を選択](https://simpleasyty.com/ja/simple-tables/docs/forge-storage/) | 対応 — 保存形式セレクター | 同等の選択機能の記載なし | 同等の選択機能の記載なし |
| [管理者が許可する方式と既定値を設定](https://simpleasyty.com/ja/simple-tables/docs/forge-storage/) | 対応 — アプリ → Simple Tables → 設定 | 同等のポリシーの記載なし | 同等のポリシーの記載なし |
| [機密ラベルで Forge ストレージを選択](https://simpleasyty.com/ja/simple-tables/docs/forge-storage/) | 対応 — Atlassian Store が必須 | 同等の手順の記載なし | 同等の手順の記載なし |
| 料金 |  |  |  |
| アプリの料金 | 無料 | 有料 | 有料 |

## 判断の中心

既存テーブルデータのインポートインタラクティブ表示

Simple Tables は、Confluence ページでデータをインポートしたり、既存のテーブルを拡張したりして、インタラクティブな公開ビューを作るチーム向けです。

## 選び方

適切なアプリは、データを Confluence に取り込む方法と、閲覧者が使う方法で決まります。

Simple Tables を選ぶ

ファイルのインポート、既存 Confluence テーブルの直接拡張、計算、シンプルなインタラクティブ表示の公開が必要な場合。

代替製品を検討する

チームがすでに特定のレポートスイートやマクロツールキットを標準としており、その拡張ワークフローが必要な場合。

[Simple Tables のドキュメント →](https://simpleasyty.com/ja/simple-tables/docs/introduction/)

✓ 対応 · × 同等の機能の記載なし。

メタデータの保存先

## Simple Metadata はデータを Forge に保存

有効なスキーマ、メタデータ、レポートインデックスは Forge SQL を使用します。履歴とスキーマの改訂は Forge KVS に保存します。Page Properties のインポートはデータをコピーし、元のマクロも残します。

| 機能 | Simple Metadata スキーマに基づくページデータ | Metadata for Confluence メタデータ管理 | レポート / ネイティブプロパティ レポートとコンテンツプロパティ |
| --- | --- | --- | --- |
| コンプライアンスの証跡 |  |  |  |
| [スキーマに基づく統制記録](https://simpleasyty.com/ja/simple-metadata/docs/compliance/) | はい | カスタムメタデータ構造 | 接続したデータソースによる |
| [必須フィールド、型、制約](https://simpleasyty.com/ja/simple-metadata/docs/schemas/) | はい | メタデータのフィールドとカテゴリー | レポート作成ブロック / ソースフィールド |
| [ページごとの準拠状態と修復ガイド](https://simpleasyty.com/ja/simple-metadata/docs/capture-entry/) | はい | メタデータ品質のワークフロー | 主要機能としての記載なし |
| [証跡の担当者、ステータス、範囲、確認日](https://simpleasyty.com/ja/simple-metadata/docs/compliance/) | はい | カスタムフィールド | Page Properties のフィールド |
| [メタデータ値の履歴](https://simpleasyty.com/ja/simple-metadata/docs/entries-and-history/) | はい | いいえ | ページのバージョン履歴のみ |
| [レビュー資料用の証跡データのエクスポート](https://simpleasyty.com/ja/simple-metadata/docs/import-export/) | はい | 未確認 | いいえ |
| 入力マクロの表示とアクセス |  |  |  |
| [入力マクロのレイアウト](https://simpleasyty.com/ja/simple-metadata/docs/capture-macro/) | 通常、コンパクト、カード | 未確認 | 未確認 |
| [ページでの表示範囲](https://simpleasyty.com/ja/simple-metadata/docs/capture-macro/) | 空のフィールドを非表示、編集者のみ、またはブロックを非表示 | 表示するフィールドを選択 | コンテンツプロパティのブロックを非表示 |
| [非表示フィールドもレポート対象](https://simpleasyty.com/ja/simple-metadata/docs/capture-macro/) | はい | 非表示フィールドで絞り込み | はい |
| テンプレートとガバナンス |  |  |  |
| [再利用可能なスキーマテンプレートから開始](https://simpleasyty.com/ja/simple-metadata/docs/create-schema-template/) | はい | ページとテンプレートのメタデータフィールド | Page Properties のテンプレート |
| [ISO 27001、SOC 2、GDPR の組み込みスキーマテンプレート](https://simpleasyty.com/ja/simple-metadata/docs/create-schema-template/) | はい | 未確認 | 未確認 |
| [ネストしたオブジェクトと配列](https://simpleasyty.com/ja/simple-metadata/docs/create-schema-scratch/) | はい | 未確認 | 未確認 |
| [スペース、ラベル、グループによるスキーマの利用制限](https://simpleasyty.com/ja/simple-metadata/docs/schemas/) | はい | いいえ | スペースとコンテンツの範囲 |
| [スキーマ変更後のバックグラウンド照合](https://simpleasyty.com/ja/simple-metadata/docs/reconciliation/) | はい | 未確認 | 未確認 |
| インポートと移行 |  |  |  |
| [スキーマを JSON/YAML パッケージとしてエクスポート](https://simpleasyty.com/ja/simple-metadata/docs/import-export/) | はい | 未確認 | いいえ |
| [JSON/YAML スキーマパッケージをインポート](https://simpleasyty.com/ja/simple-metadata/docs/import-schema-package/) | スキーマのみ。ページデータは別扱い | 未確認 | いいえ |
| [既存の Page Properties をインポート](https://simpleasyty.com/ja/simple-metadata/docs/page-properties/) | スキーマとページデータをガイド付きで取り込み | 未確認 | Page Properties をそのまま使用 |
| レポート |  |  |  |
| [ページ横断レポート](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | はい | はい | はい |
| [レポート内検索](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | はい | 未確認 | 未確認 |
| [閲覧者向けフィルター](https://simpleasyty.com/ja/simple-metadata/docs/report-filters/) | インデックス付きフィールドの型別フィルター | ライブフィルター | 設定済みのレポートフィルター |
| [並べ替えとグループ化](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | はい | 未確認 | 設定済みの並べ替え |
| [レポートのアクション](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | 全画面表示と CSV ダウンロード | 未確認 | 未確認 |
| 列と表示 |  |  |  |
| [レポート列の並べ替え](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | はい | 選択したフィールドの順序 | 設定した列の順序 |
| [レポート見出しの名前変更](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | はい | 未確認 | タイトル列のみ |
| [レポート列の非表示](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | はい | 表示フィールドを選択 | 表示する列を指定 |
| [列のスタイルと配置](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | 文字装飾、配置、色 | 未確認 | 未確認 |
| [レポートの表示密度と表の色](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | 標準・コンパクト、見出し・行・グループの色 | 未確認 | 未確認 |
| 信頼性とエコシステム |  |  |  |
| [Runs on Atlassian](https://marketplace.atlassian.com/apps/88109967/simple-metadata-for-confluence?hosting=cloud&tab=overview) | はい | Cloud Fortified | Confluence 標準機能 |
| [顧客メタデータを Atlassian のインフラ内に保存](https://simpleasyty.com/ja/simple-metadata/docs/forge-storage/) | Forge SQL と KVS | パートナーの保存方式は未確認 | Atlassian のコンテンツプロパティ |
| [データ所在地](https://simpleasyty.com/ja/simple-metadata/docs/data-residency/) | Confluence サイトに準拠 | 未確認 | Confluence サイトに準拠 |
| [メタデータレポートの Rovo 分析](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/) | Rovo が利用可能な場合に対応 | 未確認 | 未確認 |
| 料金 |  |  |  |
| [アプリの料金](https://marketplace.atlassian.com/apps/88109967/simple-metadata-for-confluence?hosting=cloud&tab=overview) | 無料 | 有料 | Confluence に含まれる |

✓ 対応 · × 同等の機能の記載なし。

データの保存先

## リレーショナルデータは Atlassian Forge 内に保存

Simple DB はテーブル、ビュー、行を Atlassian サイトの Forge SQL に保存します。Confluence ページにテーブルやカードを表示できます。他のアプリは外部データベースにクエリを実行するか、Atlassian データを PostgreSQL に同期します。

| 機能 | [Simple DB](https://simpleasyty.com/ja/simple-db/docs/introduction/) Forge SQL ワークスペース | [Circuit SQL](https://marketplace.atlassian.com/apps/400082049/circuit-sql-ai2sql-query-report-automate) 同期された PostgreSQL | [PocketQuery](https://marketplace.atlassian.com/apps/1211199/pocketquery-connect-sql-databases-rest-in-confluence) 外部 SQL / REST | [SQL Database Connector](https://marketplace.atlassian.com/apps/1238052/sql-database-connector-for-confluence) 外部 SQL |
| --- | --- | --- | --- | --- |
| データの保存先とソース |  |  |  |  |
| [Atlassian がホストするデータベース](https://simpleasyty.com/ja/simple-db/docs/runs-on-atlassian/) | はい | いいえ | いいえ | いいえ |
| [組み込みの Forge SQL データベース](https://simpleasyty.com/ja/simple-db/docs/storage-and-limits/) | はい | いいえ | いいえ | いいえ |
| 独自のデータを作成・管理 |  |  |  |  |
| [Atlassian 外のデータベースが不要](https://simpleasyty.com/ja/simple-db/docs/forge-storage/) | はい | いいえ | いいえ | いいえ |
| [Forge SQL で行を作成・編集](https://simpleasyty.com/ja/simple-db/docs/database-objects/) | はい | いいえ | いいえ | いいえ |
| [Forge SQL のテーブルとサンプルデータを持つテンプレートを導入](https://simpleasyty.com/ja/simple-db/docs/templates/) | はい | いいえ | いいえ | いいえ |
| [ガイド付きのテーブル・SQL ビルダー](https://simpleasyty.com/ja/simple-db/docs/sql-editor/) | 有効な場合 | 未確認 | 未確認 | 未確認 |
| [テーブル、ビュー、クエリをプロジェクトで整理](https://simpleasyty.com/ja/simple-db/docs/projects/) | はい | 未確認 | 未確認 | 未確認 |
| SQL ワークフロー |  |  |  |  |
| [SQL クエリの実行](https://simpleasyty.com/ja/simple-db/docs/sql-studio/) | はい | はい | はい | はい |
| [SQL エディター／ワークベンチ](https://simpleasyty.com/ja/simple-db/docs/sql-studio/) | SQL Studio | SQL ワークベンチ | クエリエディター | SQL エディター |
| [再利用するクエリの保存](https://simpleasyty.com/ja/simple-db/docs/sql-studio/) | はい | はい | はい | 設定済みクエリ |
| [SQL エンジン](https://simpleasyty.com/ja/simple-db/docs/storage-and-limits/) | Forge SQL (MySQL/TiDB) | PostgreSQL | 接続先データベース | 接続先データベース |
| インポート・エクスポートとバックグラウンド処理 |  |  |  |  |
| [互換性のある .sql ファイルをエディターに読み込み](https://simpleasyty.com/ja/simple-db/docs/sql-import-export/) | はい | 未確認 | 未確認 | 未確認 |
| [エディターの SQL を .sql ファイルに出力](https://simpleasyty.com/ja/simple-db/docs/sql-import-export/) | はい | 未確認 | 未確認 | 未確認 |
| [SQL スクリプトをバックグラウンドで実行](https://simpleasyty.com/ja/simple-db/docs/processes/) | はい | 未確認 | 未確認 | 未確認 |
| [バックグラウンド実行の文ごとの結果を確認](https://simpleasyty.com/ja/simple-db/docs/processes/) | はい | 未確認 | 未確認 | 未確認 |
| [SQL ジョブの実行中も作業を継続](https://simpleasyty.com/ja/simple-db/docs/processes/) | はい | 未確認 | 未確認 | 未確認 |
| Confluence での結果表示 |  |  |  |  |
| [ページにクエリ結果を表示](https://simpleasyty.com/ja/simple-db/docs/macros/) | はい | はい | はい | はい |
| [テーブル表示](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | はい | はい | はい |
| [カード表示](https://simpleasyty.com/ja/simple-db/docs/card-results/) | 有効な場合 | 未確認 | 未確認 | 未確認 |
| [メトリクス表示](https://simpleasyty.com/ja/simple-db/docs/macros/) | 有効な場合 | 未確認 | 未確認 | 未確認 |
| [単一のインライン値](https://simpleasyty.com/ja/simple-db/docs/macros/) | はい | 未確認 | 未確認 | 未確認 |
| [CSV エクスポート](https://simpleasyty.com/ja/simple-db/docs/sql-import-export/) | はい | 未確認 | [はい](https://help.livelyapps.com/pocketquery-for-confluence-cloud/csv-export) | [はい](https://marketplace.atlassian.com/apps/1238052/sql-database-connector-for-confluence) |
| インタラクティブなテーブル機能 |  |  |  |  |
| [型別フィルターと AND/OR グループ](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | 未確認 | 未確認 |
| [並べ替えとページ分割](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | はい | はい |
| [グループ化と合計・平均・最小・最大](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | 未確認 | 未確認 |
| [通貨・パーセント・日付の書式](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | はい | 未確認 |
| [進捗バーと列挙型フィールド](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | 未確認 | 未確認 |
| [Confluence のユーザー・ページ・スペースのフィールド](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | 未確認 | 未確認 |
| [再利用できる結果ビューのプリセット](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | 未確認 | 未確認 |
| [対応する行のインライン・フォーム編集](https://simpleasyty.com/ja/simple-db/docs/table-results/) | はい | 未確認 | 未確認 | 未確認 |
| 信頼性とエコシステム |  |  |  |  |
| [Runs on Atlassian の適格性](https://simpleasyty.com/ja/simple-db/docs/runs-on-atlassian/) | はい | 未確認 | 未確認 | 未確認 |
| [顧客データを Atlassian インフラに保存](https://simpleasyty.com/ja/simple-db/docs/runs-on-atlassian/) | Forge SQL と KVS | いいえ | いいえ | いいえ |
| [データベースの所在地は Confluence サイトに準拠](https://simpleasyty.com/ja/simple-db/docs/data-residency/) | はい | AWS リージョン | 接続先データベース | 接続先データベース |
| 料金 |  |  |  |  |
| [アプリの料金](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence) | [無料](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence) | 有料 | 有料 | 有料 |

✓ 対応 · × 同等の機能の記載なし。

## 製品比較

- [Simple Tables と Advanced Tables for Confluence の比較](https://simpleasyty.com/ja/compare/simple-tables-vs-advanced-tables/)

- [Simple Tables と Table Filter, Charts & Spreadsheets の比較](https://simpleasyty.com/ja/compare/simple-tables-vs-table-filter-charts-spreadsheets/)

- [Confluence ネイティブテーブルと Simple Tables の比較](https://simpleasyty.com/ja/compare/native-confluence-tables-vs-simple-tables/)

- [Simple Metadata と Communardo Metadata の比較](https://simpleasyty.com/ja/compare/simple-metadata-vs-communardo-metadata/)

- [Simple Metadata と Confluence Page Properties の比較](https://simpleasyty.com/ja/compare/simple-metadata-vs-page-properties/)

- [Simple DB と Confluence 標準データベースの比較](https://simpleasyty.com/ja/compare/simple-db-vs-confluence-databases/)

- [Confluence データベースか Simple Tables か？](https://simpleasyty.com/ja/compare/confluence-databases-vs-simple-tables/)
