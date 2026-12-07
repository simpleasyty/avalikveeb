---
url: https://simpleasyty.com/ja/simple-tables/docs/data-residency/
language: ja
---

保存とプライバシー

# データ所在地

Simple Tables は主要なテーブル内容を Atlassian がホストする Confluence と Forge に保持します。この内容に Simpleasyty が運営する外部データベースは使用しません。

実際の動作を見る

英語の公開デモ · ログイン不要

[デモガイドを見る](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133758999)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## テーブルデータの保存先

データの保存先は、データ元と保存時に選んだ方法によって決まります。以下で 4 つの保存場所を比較できます。

Confluence ページ上

インラインで保存される貼り付けまたはインポートしたデータでは、テーブルデータと設定はそのページ上のマクロとともに保存されます。

ネイティブテーブル内

Simple Table with Body では、ページ上の Confluence テーブルが編集者の作業対象となるソースのままです。

ページ添付ファイルとして

大きなデータセット、または保存を選択した場合、Simple Tables は同じ Confluence ページの添付ファイルとしてテーブルデータを保持します。

Atlassian Store (Forge)

静的な行は Forge ストレージに保存され、マクロはその参照を保持します。

## ここでのデータ所在地の意味

Confluence のページ内容と添付ファイルにはサイトのデータ所在地設定が適用されます。Atlassian Store は、ホストサイトのデータ所在地に対応する Forge ストレージを使用します。Simple Tables 独自のリージョン選択はありません。

## ページを削除するとどうなりますか？

ページ内容、ネイティブテーブル、添付ファイルは Confluence のページのライフサイクルと復元ルールに従います。Atlassian Store のデータは別途保存されるため、ページの削除を Forge データも消去されたことの確認として扱わないでください。保存先を変更しても、以前のページバージョン、添付ファイル、エクスポート済みコピーは変更されません。

- [**保存方法と保持期間を比較する** ページ内容、添付ファイル、Atlassian Store と、それぞれの保持について比較します。](https://simpleasyty.com/ja/simple-tables/docs/forge-storage/)

## 外部ソース

URL ベースのデータソースを使用する場合、ソースシステムには独自のデータ所在地と保持ポリシーがあります。

関連する確認情報

## セキュリティまたはベンダーレビュー向け

データの外部送信なし、Runs on Atlassian、プラットフォームアーキテクチャの公開情報をご確認ください。

[**データの外部送信なし** アプリが宣言している外部データフローを確認します。](https://simpleasyty.com/ja/simple-tables/docs/data-egress/)[**Atlassian 上で動作** ホスティングとデータ処理におけるバッジの意味を確認します。](https://simpleasyty.com/ja/simple-tables/docs/runs-on-atlassian/)[**プラットフォームアーキテクチャ** プラットフォームの境界とデータの経路を確認します。](https://simpleasyty.com/ja/trust-center/platform/architecture/)
