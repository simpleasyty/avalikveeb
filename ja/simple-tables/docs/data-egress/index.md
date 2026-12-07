---
url: https://simpleasyty.com/ja/simple-tables/docs/data-egress/
language: ja
---

保存とプライバシー

# テーブルデータは Atlassian 内に保持されますか？

通常のテーブル操作では保持されます。Simple Tables は Confluence と Atlassian Forge 内でテーブルを処理し、その内容を Simpleasyty のサーバーへ送信しません。

実際の動作を見る

英語の公開デモ · ログイン不要

[デモガイドを見る](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134381569)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Atlassian 内に保持されるもの

テーブルの値、列名、計算結果、フィルター、設定は Atlassian 内に保持されます。取り込んだ CSV・JSON・Excel ファイルや Confluence のネイティブテーブルも同様です。静的データは選択した保存方法により、ページ、ページ添付ファイル、または Atlassian Store（Forge）に保存されます。

## 外部接続が発生する場合

アプリは利用状況を把握するため、限られた分析データを Amplitude に送る場合があります。テーブルの値、セルの文章、ファイル内容は含まれません。テーブル機能にこの接続は必要ありません。

編集者が外部 URL をデータソースとして明示的に設定した場合、アプリはそのシステムからデータを読み取ります。そのソースには独自の保存先とアクセス規則が適用されます。

## 確認方法

Simple Tables には Runs on Atlassian バッジが付いています。Atlassian はホスティング、データ所在地、外部接続の管理を確認します。技術的な詳細は公式要件で確認できます。

- [**Atlassian の Runs on Atlassian 要件** ホスティング、データ所在地、外部接続に関する公式基準。](https://developer.atlassian.com/platform/forge/runs-on-atlassian-apps/)
