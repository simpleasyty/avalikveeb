---
url: https://simpleasyty.com/ja/guides/sort-table-in-confluence/
language: ja
---

Simple Tables

# Confluence でテーブルを並べ替える

Confluence はネイティブテーブルの行を閲覧者向けに並べ替えられます。Simple Tables では並べ替えを再利用可能なテーブル設定の一部にできます。

使い始める  10 分の実践目安

## このガイドで作るもの

工数や期限で並べ替えられ、数値と日付が正しく扱われるタスク一覧を作ります。

## 始める前に

- Confluence に Simple Tables がインストールされ、例のページを編集できること。

- 少量の代表的なデータ。練習中は Task、Team、Status、Hours、Due の見出しをそのまま使います。

## 具体例

結果を再現するための 4 件のタスク

```
Task,Team,Status,Hours,Due
Alpha,Platform,Open,8,2027-01-15
Beta,Platform,Done,5,2027-02-01
Gamma,Support,Open,3,2027-01-20
Delta,Support,Done,0,2027-02-05
```

1

## ネイティブテーブルを並べ替える

ページを公開し、ヘッダーセルの並べ替え操作を選択して表示順を変更します。

- 1ヘッダー行を設定する

- 2対象の列を選ぶ

- 3再度選択して方向を変更する

2

## Simple Tables で並べ替える

設定を開き、列のデータ型を確認してマクロを公開します。その後、テーブルヘッダーから並べ替えます。

3

## 結果を確認する

空の値、数値、日付、混在テキストをテストします。期待どおりに並ばない場合は、まずデータ型を確認してください。

## 結果を確認する

- Hours の昇順は Delta、Gamma、Beta、Alpha（0、3、5、8）です。

- Due の昇順は Alpha、Gamma、Beta、Delta です。レコード全体が一緒に移動することを確認します。

- 公開ページを再読み込みし、保存済みの設定と閲覧者の一時的な操作を区別します。

## 期待した結果にならない場合

### 8 が 30 より前に表示される

Number 型と元の値を確認します。識別子は Text のままにし、数量の場合に限って単位文字列の扱いを見直します。

### 並べ替えボタンがない

Display で Sorting を有効にします。ピボットの親見出しではなく、通常の列見出しを確認してください。

## ドキュメントで詳しく確認

- [並べ替え](https://simpleasyty.com/ja/simple-tables/docs/sorting/)

- [列のデータ型](https://simpleasyty.com/ja/simple-tables/docs/data-type-column/)

## この手順についての質問

**アプリなしでも Confluence で並べ替えできますか？** 

はい。公開済みのネイティブテーブルには、列見出しによる並べ替えがあります。

**数値の並びが不自然になるのはなぜですか？** 

文字列として扱われた値は文字列順になります。数値順が必要な列は Number 型にしてください。

## 出典

- [Atlassian のネイティブテーブルガイド](https://www.atlassian.com/software/confluence/resources/guides/best-practices/make-tables)
