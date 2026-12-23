---
url: https://simpleasyty.com/ja/simple-metadata/docs/runs-on-atlassian/
language: ja
---

信頼とセキュリティ

# Atlassian 上で動作 — Simple Metadata

Simple Metadata の Atlassian Forge 上での処理と保存、およびインストール前の確認事項について説明します。

実際の動作を見る

Simple Tables による公開スナップショット。実際のマクロにはログインとアクセス権が必要です。

[公開プレビューを見る](https://simpleasyty-demo.atlassian.net/wiki/spaces/METADATADEMO/overview)

## Runs on Atlassian とは？

Runs on Atlassian（ROA）は、Atlassian Marketplace にある対象の Forge アプリに付与される信頼性バッジです。処理とストレージが Atlassian のインフラ内にあり、データ所在地と外部送信の管理に関する Atlassian の要件を満たすアプリを見分けやすくします。

## アプリデータの保存先と流れを、より簡単に理解できます。

チームでの導入を検討する際に、次の 3 つの範囲を確認してください。

## このバッジが実際に意味すること

Simple Metadata は Atlassian Forge 上で動作します。Forge SQL にリレーショナルデータを、Forge KVS に補助的なレコードを保存します。開発とサポートは Simpleasyty、ホスティング基盤は Atlassian が提供します。バッジは Atlassian の推奨を意味せず、権限とプライバシーの確認に代わるものではありません。

## 利用状況分析とデータベースの内容

アプリは Forge のデータ保存とは別に、限定的な外部利用状況分析を宣言しています。組織の要件に合わせてプライバシーポリシーと権限を確認してください。Forge 上での動作は、すべてのネットワーク通信が無効であることを意味しません。

[セキュリティとプライバシーを確認](https://simpleasyty.com/ja/trust-center/security/)

[Atlassian 公式ドキュメント](https://developer.atlassian.com/platform/forge/storage-reference/sql/)
