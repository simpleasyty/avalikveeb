---
url: https://simpleasyty.com/ja/guides/build-kpi-dashboard-in-confluence/
language: ja
---

Simple DB

# SQL 結果から KPI ボードを作る

KPI は値と目標が同じ意味で結び付いて初めて役立ちます。小さな確認済みクエリで表示を設定し、その後に固定値を実データの集計へ置き換えます。

作業の流れを作る  20 分の実践目安

## このガイドで作るもの

承認済み管理策 11・目標 12 と、別の未解決リスク値を表示する再利用可能な Metrics ビューを作ります。

## 始める前に

- Metrics ビューを使える Simple DB と、ソースクエリまたはビューを保存する権限。

- 正の目標値と、Higher is better または Lower is better の業務上の意味。

## 具体例

既知の値を返す読み取り専用クエリ

```sql
SELECT 11 AS approved_controls,
       12 AS required_controls,
       2 AS open_risks;
```

1

## 数値の集計結果を返す

例の SELECT を実行し、3 つの数値列を持つ 1 行を確認します。実データへ置き換えるときは SQL で先に集計します。Columns モードは、最初の結果行から選択された数値を読み取ります。

2

## Metrics ビューを作る

New view で Metrics を選び、Columns を使います。approved_controls と open_risks を選択し、required_controls は最初のタイルの目標として使うため表示対象から外します。各値にわかりやすいタイトルと説明を付けます。

3

## 意味のある目標を設定する

approved_controls の固定目標を 12、比較を Higher is better、表示を Gauge または Progress bar にします。値は 11、進捗は約 91.7% です。Percent という数値書式は表示を変えるもので、目標に対する計算を置き換えるものではありません。

4

## リスク値を別に設定する

open_risks は Integer にします。実際の上限があるなら正の目標と Lower is better を使い、リスク増加を不利な方向として表します。列別設定により、完了指標とリスクで異なる比較と書式を使えます。

5

## カテゴリ別なら Rows を使う

各 SQL 行がチームや地域を表す場合は Rows にし、ラベル列、数値列、必要なら行別目標を対応付けます。SQL でカテゴリ集計し、件数も確認します。Metrics は読み取り専用で、最大 48 タイルです。

6

## 保存して公開する

設定を適用し、ソースクエリにビューを保存します。ページの Simple DB マクロでソースとビューを選び、プレビューを確認して公開します。閲覧者でも試し、表示値を元の SQL 結果と照合してください。

## 結果を確認する

- approved_controls が 11・目標 12 で、required_controls が余分な KPI になっていません。

- 値が目標を超えても表示値は残り、進捗の塗りだけが 100% に制限されます。

- 複数行は SQL で集計するか、意図して Rows と明示的な対応付けを使います。

## 期待した結果にならない場合

### 多くのデータが KPI に含まれない

Columns は最初の結果行を使います。SQL で集計するか、Rows へ切り替えてフィールドを対応付けます。

### 目標はあるがバーが出ない

値が数値であること、正の目標、比較方向、Gauge または Progress bar の表示設定を確認します。

## ドキュメントで詳しく確認

- [Metrics の設定](https://simpleasyty.com/ja/simple-db/docs/metric-results/)

- [ビューを保存](https://simpleasyty.com/ja/simple-db/docs/result-views/)

- [SQL で集計](https://simpleasyty.com/ja/simple-db/docs/sql-editor/)

- [ボードを公開](https://simpleasyty.com/ja/simple-db/docs/macros/)

## この手順についての質問

**KPI タイルからレコードを編集できますか？** 

いいえ。Metrics は読み取り専用です。編集には、対応するテーブルまたはカードビューと必要な権限を使います。
