---
url: https://simpleasyty.com/ja/simple-db/docs/introduction/
language: ja
---

はじめに

# Simple DB for Confluence の概要

Atlassian Forge にリレーショナルデータを作成し、SQL の結果を Confluence コンテンツとして活用します。

## Runs on Atlassian

Simple DB は Simpleasyty が開発し、Atlassian Forge が処理とストレージを提供します。SQL テーブルと行を Simpleasyty 独自のデータベースに保存する必要はありません。インストール前に Marketplace のリストとデータの取り扱いを確認してください。

## リレーショナルデータが役立つ理由

型付きの列にレコードを保存し、SQL クエリを再利用してチームのページに結果を表示できます。テーブル、ビュー、保存済みクエリが継続的な作業に共通の構造を与えます。

## データの取得元

SQL Studio でテーブルや行を作成するか、ガイド付きビルダーやソリューションテンプレートを使用します。クエリは現在のアプリインストールのデータベースを参照します。

互換性のある .sql スクリプトの読み込み、SQL テキストや結果の CSV 出力、長いジョブのバックグラウンド実行も利用できます。

テーブルの結果には型別フィルター、グループ集計、列の書式、行の編集、再利用可能な結果ビューがあります。読み取り結果では Cards と Metrics を利用できます。目標、進捗バー、ゲージ付きの KPI タイルを作成し、テーブルとカードでテキスト検索、条件フィルター、両方、バーの非表示を選べます。ガイド付き SQL ビルダーは引き続きサイトの設定に依存します。

Chart ビューでは Suggested Charts を使い、結果から推移、内訳、比較を見つけて、グループ、計算、スタイルを調整できます。役立つビューを保存してページに埋め込めます。

- [Suggested Charts を見る](https://simpleasyty.com/ja/simple-db/docs/suggested-charts/)

- [KPI・メトリクスビューを設定](https://simpleasyty.com/ja/simple-db/docs/metric-results/)

## データの保存先

リレーショナルテーブルと行は Forge SQL、補助的なアプリレコードは Forge KVS に保存されます。各 Confluence インストールには独立したデータベースがあります。ページマクロはページ本文にデータベースのコピーを保存せず、オブジェクトを参照します。

## 何をしますか？

- [**Simple DB for Confluence をインストール** Atlassian Marketplace から Simple DB をインストールし、SQL ワークスペースを開きます。](https://simpleasyty.com/ja/simple-db/docs/install/)

- [**クイックスタート** テーブルを作成し、クエリを実行して結果を Confluence ページに追加します。](https://simpleasyty.com/ja/simple-db/docs/quick-start/)

- [**Atlassian 上で動作 — Simple DB** Simple DB の Atlassian Forge 上での処理と保存、およびインストール前の確認事項について説明します。](https://simpleasyty.com/ja/simple-db/docs/runs-on-atlassian/)

- [**SQL Studio を使う** データベースオブジェクトを参照し、SQL を編集してクエリ結果を確認します。](https://simpleasyty.com/ja/simple-db/docs/sql-studio/)

- [**テンプレートを使う** Templates ギャラリーから初期データモデルとサンプル SQL をインストールします。](https://simpleasyty.com/ja/simple-db/docs/templates/)

- [**SQL とデータのインポート・エクスポート** 互換性のある SQL スクリプトを Studio に読み込み、SQL テキストやクエリ結果を出力します。](https://simpleasyty.com/ja/simple-db/docs/sql-import-export/)

- [**バックグラウンド処理** 長い SQL 実行やテンプレート処理をバックグラウンドで進めながら作業を続けます。](https://simpleasyty.com/ja/simple-db/docs/processes/)
