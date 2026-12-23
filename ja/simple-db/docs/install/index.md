---
url: https://simpleasyty.com/ja/simple-db/docs/install/
language: ja
---

はじめに

# Simple DB for Confluence をインストール

Atlassian Marketplace から Simple DB をインストールし、SQL ワークスペースを開きます。

## 始める前に

Confluence Cloud サイトとアプリをインストールできる管理者が必要です。このガイドは Simple DB for Confluence が対象です。Jira のインストールは別のデータベースを使用します。

インストールを開始

## Marketplace でアプリを開く — Simple DB for Confluence

Atlassian Marketplace から Simple DB をインストールし、SQL ワークスペースを開きます。

[Atlassian Marketplace で見る](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

## インストールを完了する

- 1

### サイトを選択

Marketplace で Simple DB for Confluence を開き、Get it now と対象の Confluence サイトを選択します。

- 2

### 確認してインストール

要求される権限を確認し、Atlassian のインストール手順を承認します。完了を待ってください。インストールしても、すべてのユーザーに全オブジェクトへのアクセス権が付与されるわけではありません。

- 3

### Simple DB を開く

Confluence で Apps → Simple DB を開きます。SQL Studio でテーブルやクエリを作成するか、テンプレートから始めます。結果を共有する前にオブジェクトのアクセス権を確認してください。

- 4

### 公開読み取りのために更新する

公開ページの読み取りは Simple DB 5.0.0 から利用できます。ログイン済み閲覧者の表示を修正した 5.1.0 以降を使用してください。5.0.0 はページ権限を確認する read:content.permission:confluence を追加します。Atlassian が更新時に新しい権限の承認を求めた場合は、Confluence 管理者に確認と承認を依頼してください。更新によってサイト、スペース、既存のマクロへの公開アクセスが有効になることはありません。
