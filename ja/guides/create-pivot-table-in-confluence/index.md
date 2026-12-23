---
url: https://simpleasyty.com/ja/guides/create-pivot-table-in-confluence/
language: ja
---

Simple Tables

# Confluence でピボットテーブルを作成する

ピボットテーブルは、繰り返し出現するレコードを1つ以上のカテゴリで要約します。各行の意味が明確なデータから始めます。

さらに活用する  20 分の実践目安

## このガイドで作るもの

元の 16 時間と照合できる Team × Status の集計を作り、件数と合計を区別します。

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

## ソースを準備する

1行につき1レコードを使用し、地域、担当者、ステータスなどのカテゴリを別の列に保持します。測定値は数値として保存します。

2

## ピボットを設定する

ピボット設定を開き、行のディメンション、値の列、集計を選択して、生成された要約を確認します。

- 1カテゴリのフィールドを選択

- 2数値の値を選択

- 3集計を選択

- 4合計と空のカテゴリを確認

3

## 読みやすい要約を公開する

短いラベルを使い、1つのビューに多すぎるディメンションを置かないようにします。必要に応じて詳細テーブルにリンクします。

## 結果を確認する

- 行に Team、列に Status、値に Hours、集計に SUM を指定します。

- Platform は Open 8・Done 5、Support は Open 3・Done 0 で、総計は 16 です。

- COUNT に切り替えると各チーム 2 タスクです。時間のレポートを共有する前に SUM に戻します。

## 期待した結果にならない場合

### 時間ではなく件数が表示される

値の列と集計を確認します。COUNT は件数、SUM は数値の Hours を合計します。

### 合計が大きすぎる

元データの重複や小計行を確認します。ピボットは受け取ったすべての行を集計します。

## ドキュメントで詳しく確認

- [ピボットテーブル](https://simpleasyty.com/ja/simple-tables/docs/pivot-tables/)

- [グループ集計](https://simpleasyty.com/ja/simple-tables/docs/column-aggregation/)

## この手順についての質問

**ピボットにはどのような形式が適していますか？** 

1 行が 1 イベントまたは 1 項目を表し、カテゴリと数値が別列になっているデータです。

**合計ではなく行数を数えられますか？** 

はい。COUNT は文書化された集計方法の 1 つです。
