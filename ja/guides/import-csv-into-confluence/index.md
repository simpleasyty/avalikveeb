---
url: https://simpleasyty.com/ja/guides/import-csv-into-confluence/
language: ja
---

Simple Tables

# CSV を Confluence にインポートする

CSV は別のシステムが行と列をエクスポートでき、Confluence へのライブ接続が不要な場合に実用的なソースです。

使い始める  10 分の実践目安

## このガイドで作るもの

型が予測どおりに扱われ、元の CSV を更新する手順が明確なタスクテーブルを作ります。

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

## CSV を確認する

区切り文字、ヘッダー行、文字エンコーディング、引用符を確認します。一貫した列値は自動型検出に役立ちます。

2

## テーブルを作成する

Simple Table を追加し、CSV を貼り付けるかファイルを選択してプレビューを確認し、列と表示を設定して公開します。

- 1CSV を貼り付けるか選択

- 2見出しを確認

- 3数値と日付を確認

- 4必要なコントロールを有効化

- 5公開

3

## データを更新する

ソースが変わったらマクロを編集してデータを置き換えるか更新します。構造変更後は計算とグループ化を確認します。

## 結果を確認する

- 例をそのまま貼り付けると、5 列・4 データ行になります。

- Hours は Number、Due は Date、タスク名は Text にし、Hours の合計 16 を確認します。

- CSV の差し替え後は列の対応、計算、保存済み条件を確認してから公開します。

## 期待した結果にならない場合

### 引用符付きの値から余分な列ができる

元ファイルの区切り文字と引用符を確認します。カンマや改行を含む少量の例も試してください。

### 識別子の先頭の 0 が消える

識別子は Text にします。数字だけの値でも、数量とは限りません。

## ドキュメントで詳しく確認

- [CSV または JSON を貼り付け](https://simpleasyty.com/ja/simple-tables/docs/paste/)

- [ファイルのアップロード](https://simpleasyty.com/ja/simple-tables/docs/file-upload/)

- [検索](https://simpleasyty.com/ja/simple-tables/docs/search-bar/)

## この手順についての質問

**ファイルをアップロードせず CSV を貼り付けられますか？** 

はい。Simple Tables は CSV と JSON の貼り付けに対応します。

**数値とテキストが混在する列はどうなりますか？** 

型の検出は実際の値を使います。プレビューで混在列を確認し、必要なら意図する型を明示してください。
