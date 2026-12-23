---
url: https://simpleasyty.com/ja/guides/import-excel-into-confluence/
language: ja
---

Simple Tables

# Excel を Confluence にインポートする

Simple Tables はブラウザで XLS と XLSX を読み取り、選択したシートを Confluence ページ上の設定可能なテーブルに変換します。

使い始める  15 分の実践目安

## このガイドで作るもの

4 件の Excel データをインタラクティブなテーブルとして公開し、更新のたびに同じ確認を行えるようにします。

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

## ワークブックを準備する

明確なヘッダー行と一貫した列を使い、データセットに含まれない装飾行を削除します。

2

## ファイルをインポートする

Simple Table マクロを追加し、ワークブックを選択またはアップロードして、シートを選び、プレビューを確認します。

- 1Simple Table を追加

- 2XLS/XLSX を選択

- 3見出しとデータ型を確認

- 4コントロールを設定

- 5ページを公開

3

## 公開前に検証する

日付、ゼロ値、空のセル、並べ替えをプレビューで確認します。

## 結果を確認する

- 例をシートに入力して XLSX で保存し、取り込み後のデータが 4 行であることを確認します。

- Hours の合計は 16、Delta は数値の 0、Due は日付として並べ替えられます。

- 選択したシートを確認します。元ファイルを変更して再取り込みし、件数をもう一度確認します。

## 期待した結果にならない場合

### タイトルや合計行がデータに入る

見出しを 1 行だけ持つ長方形のデータにします。装飾行や元データの小計行を除いてください。

### Excel の編集が公開テーブルに反映されない

アップロードは取り込んだ時点のデータです。自動同期を前提にせず、ソースを明示的に差し替えるか再取り込みします。

## ドキュメントで詳しく確認

- [インポートのドキュメント](https://simpleasyty.com/ja/simple-tables/docs/file-upload/)

- [列のデータ型](https://simpleasyty.com/ja/simple-tables/docs/data-type-column/)

- [計算列](https://simpleasyty.com/ja/simple-tables/docs/calculated-column/)

## この手順についての質問

**XLS と XLSX の両方を使えますか？** 

はい。両方が対応する Excel ソースとして文書化されています。

**ファイルは外部の変換サーバーへ送信されますか？** 

文書化された手順では、外部変換サービスを使わず、Forge アプリ内のクライアント側でファイルを解析します。
