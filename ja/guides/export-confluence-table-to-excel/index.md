---
url: https://simpleasyty.com/ja/guides/export-confluence-table-to-excel/
language: ja
---

Simple Tables

# Confluence テーブルを Excel にエクスポートする

Simple Tables はダウンロード操作を表示できるため、閲覧者は表示されたテーブルデータを CSV または Excel 対応のワークフローに取り込めます。

作業の流れを作る  10 分の実践目安

## このガイドで作るもの

公開テーブルと照合して、対象行と対象列が明確な XLSX または CSV を出力します。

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

## テーブルダウンロードを有効にする

Simple Table を編集し、表示設定を開き、ダウンロード操作と対応形式を有効にしてページを公開します。

- 1テーブル設定を開く

- 2ダウンロードを有効化

- 3公開

- 4閲覧者としてファイルをテスト

2

## エクスポートされる値を確認する

計算列、書式付き数値、非表示列、フィルター済み行を代表的なサンプルで確認します。

3

## CSV または Excel を選ぶ

CSV は移植性が高く処理しやすく、Excel は表計算ソフトで作業を続けるユーザーに便利です。

## 結果を確認する

- ダウンロードを有効にして Status を Open にすると、XLSX には Alpha と Gamma が入ります。

- Due を表示列から外し、出力ファイルにも含まれないことを確認します。

- 値、見出し、件数を比較します。元の Excel の数式や装飾ではなく値が出力されます。

## 期待した結果にならない場合

### 一部のレコードしか出力されない

全件が必要なら有効なフィルターを解除します。ダウンロードは現在のページだけでなく、絞り込み後の全行が対象です。

### CSV が意図しない列に分かれる

表計算ソフトの区切り文字と、カンマや改行を含む値を確認します。適した転送形式として XLSX も試してください。

## ドキュメントで詳しく確認

- [CSV または Excel をダウンロード](https://simpleasyty.com/ja/simple-tables/docs/download-csv-excel/)

- [計算列](https://simpleasyty.com/ja/simple-tables/docs/calculated-column/)

## この手順についての質問

**ページ閲覧者もダウンロードできますか？** 

はい。テーブル設定でダウンロードが有効な場合に利用できます。

**計算列も出力されますか？** 

計算列はテーブル値を生成し、文書化された出力範囲に応じて含まれます。代表的なデータで実際の手順を確認してください。
