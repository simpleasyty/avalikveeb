---
url: https://simpleasyty.com/ja/guides/calculate-totals-in-confluence-table/
language: ja
---

Simple Tables

# Confluence テーブルで合計を計算する

Simple Tables は、テーブル全体の結果にはフッターで、カテゴリ別の結果にはグループ内で要約値を計算できます。

作業の流れを作る  15 分の実践目安

## このガイドで作るもの

Hours の総計とチーム別小計を検証し、行単位の数式とデータ全体の集計を使い分けます。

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

## 集計を選ぶ

加算値には合計、代表的な平均には平均、レコードには件数、範囲には最小または最大を使います。

2

## フッター合計を設定する

テーブルを編集し、列集計を開いて数値列と集計を選び、フッター結果を有効にします。

- 1列の型を設定

- 2フッター集計を選択

- 3表示方法を選択

- 4空の値とゼロをテスト

3

## グループ別に計算する

チームや地域などでグループ化し、値の列に集計を適用します。

## 結果を確認する

- Hours を Number、フッター集計を SUM にすると 16 です。

- AVG = 4 と COUNT = 4 を比較し、意味の違いを確認します。

- Team でグループ化した Hours の合計は Platform が 13、Support が 3 です。

## 期待した結果にならない場合

### 元の Total 行まで加算される

事前計算した合計行をソースから除きます。1 タスクを 1 行とし、集計はフッターやグループに任せます。

### 空欄とゼロが同じに見える

元の値を確認します。Delta の 0 時間は実際の数値であり、空欄は値が入力されていない状態です。

## ドキュメントで詳しく確認

- [フッター集計](https://simpleasyty.com/ja/simple-tables/docs/footer-aggregation/)

- [グループ集計](https://simpleasyty.com/ja/simple-tables/docs/column-aggregation/)

- [数値列](https://simpleasyty.com/ja/simple-tables/docs/data-type-column/)

## この手順についての質問

**合計が計算されないのはなぜですか？** 

列が Text になっているか、数値として解釈できない値が含まれている可能性があります。

**平均を計算できますか？** 

はい。平均は文書化された集計と式の機能で利用できます。
