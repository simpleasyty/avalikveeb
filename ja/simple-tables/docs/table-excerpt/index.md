---
url: https://simpleasyty.com/ja/simple-tables/docs/table-excerpt/
language: ja
---

テーブルを再利用

# Table Excerpt と Table Excerpt Include

Table Excerpt と Table Excerpt Include は別の Confluence アプリのマクロです。1 か所で管理するテーブルを他のページにも表示できます。Simple Tables はこの流れでインタラクティブなテーブルを提供できます。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134152216)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## それぞれの役割

2 つのアプリは役割が異なります。先にデータ元を設定し、公開後に埋め込み表示を確認してください。

### Table Excerpt / Include

再利用するコンテンツを管理して他のページに配置します。元ページが編集場所です。

### Simple Table

検索、並べ替え、フィルターなどを備えたインタラクティブなテーブルとしてデータを表示します。

### Excerpt 専用のデータソースはありません

Simple Table のエディターには「Table Excerpt」データソースがありません。Include だけでは、別の Simple Table に行データを取り込みません。

## Simple Table を再利用する

Table Excerpt アプリが抜粋内のマクロをサポートしている場合、標準の Simple Table を再利用できます。

- 1

### 元のテーブルを作成

元ページで標準の Simple Table を作り、データソースを選びます。ページを公開してテーブルを確認します。

- 2

### 抜粋を作成

Confluence エディターで許可されている場合は、Simple Table を Table Excerpt の名前付き抜粋に含めます。

- 3

### 別のページに表示

対象ページに Table Excerpt Include を追加し、抜粋の名前と元ページを選んで公開します。

- 4

### 結果を確認

公開した対象ページで、テーブルと操作機能が正しく表示されるか確認します。

補足

マクロの入れ子は Confluence エディターと Table Excerpt アプリに依存します。ページ編集画面のプレビューと公開後の表示は異なる場合があります。

## どの Simple Tables マクロを使うか

テーブルを作成し編集する場所に合わせて選びます。

### Simple Table

ファイル、貼り付けたデータ、連携から作るテーブルに使用します。この再利用手順ではこちらを使います。

### Simple Table with Body

マクロ本文で直接編集する Confluence ネイティブテーブルに使用します。Table Excerpt Include のテーブルを入れ子にする用途には向きません。

## 例: 複数のページに同じ一覧を表示

チームは仕入先の一覧をチームページと調達ページの両方に表示したいと考えています。

元ページ

標準の Simple Table に仕入先、地域、ステータスを表示し、このページでデータ元を管理します。

Table Excerpt

エディターで組み合わせが使える場合、名前付きの抜粋にテーブルを含めます。

対象ページ

Table Excerpt Include で抜粋を表示します。元のデータを変えたら公開後の表示を再確認します。

## Excerpt アプリのガイド

Table Excerpt と Table Excerpt Include の設定方法は、アプリ提供元の資料で確認できます。

- [**Table Excerpt と Table Excerpt Include** 抜粋、名前、Include の参照元に関する提供元のガイド。](https://docs.stiltsoft.com/tfac/cloud/table-excerpt-and-table-excerpt-include-42241623.html)

テーブルを再利用

## データを再利用する別の方法

複数の Confluence ページのデータからライブテーブルを作る場合は、Simple Tables の連携機能を選んでください。

[**Confluence Content**](https://simpleasyty.com/ja/simple-tables/docs/confluence-content/)[**Page Properties**](https://simpleasyty.com/ja/simple-tables/docs/page-properties/)[**Confluence ネイティブテーブル**](https://simpleasyty.com/ja/simple-tables/docs/confluence-tables/)
