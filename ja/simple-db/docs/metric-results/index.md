---
url: https://simpleasyty.com/ja/simple-db/docs/metric-results/
language: ja
---

ページマクロとビュー

# KPI・メトリクスビューを設定

SQL の結果を、目標、進捗バー、ゲージ付きの KPI タイルで表示します。

## Metrics ビューを作成

SQL Studio で SELECT クエリを実行し、New view で表示形式に Metrics を選びます。読み取り結果では専用の機能スイッチなしで利用できます。INSERT、UPDATE、DELETE の実行確認は表示できません。

Apply で設定を適用し、ソースに結果ビューを保存すると再利用できます。Confluence ページで Simple DB マクロを挿入し、ソースと保存済みビューを選ぶか、マクロ内で Metrics 表示を設定します。マクロを保存してページを公開します。

## Columns：数値列ごとにタイルを表示

既定のメトリクスソースは Columns です。最初の結果行から選択した数値列を読み取ります。複数のレコードを要約する場合は SQL で集計してください。表示する列と順序を選べます。

選択した列を展開すると、タイトル、説明、固定目標、目標の表示方法、数値書式、比較方法を設定できます。タイルごとに異なる設定が可能です。

## Rows：結果行ごとにタイルを表示

チーム、国などのカテゴリごとに SQL が1行を返す場合は Rows を選びます。ラベル列と値列を割り当て、行ごとに目標が異なる場合は目標列も指定します。目標列がない場合は固定目標を設定できます。

Rows では数値書式、比較方法、目標の表示方法をすべてのタイルで共有します。カテゴリ別の合計は SQL GROUP BY で事前に計算してください。

## 目標と進捗を比較

完了数や売上の目標には Higher is better、予算や上限には Lower is better を選びます。正の目標値を設定し、Number only、Progress bar、Gauge から選びます。目標と比較方法がない場合は、進捗表示なしで値を表示します。

バーとゲージは値を目標で割った割合で埋まり、塗りつぶしは100%で止まります。表示する値は目標を超えることができます。比較方法によって色の意味が変わり、Higher is better では目標の達成が望ましく、Lower is better では上限への到達や超過が望ましくない状態になります。

## 書式と配置を設定

Auto、Number、Percent、Integer、Humanized を選べます。Humanized は大きな値を K、M、B、T で短縮し、例えば 1.56K と表示します。Columns ではタイルごとに書式を設定できます。

1行に1〜5枚のタイルを並べ、Comfortable または Compact の密度を選びます。Metrics は読み取り専用で、最大48枚のタイルを表示します。レコードを編集する場合はテーブルまたはカードビューを使ってください。

## 例：リリース前の承認数

このクエリは単独で実行でき、データを作成・変更しません。Columns を選び、approved_controls のみをメトリクスとして残し、タイトルを Approved controls、目標を12に設定します。Higher is better と Gauge を選ぶと、12件中11件と表示します。実際のデータには、サンプルの定数を自分の確認項目の集計に置き換えてください。

```sql
SELECT 11 AS approved_controls, 12 AS required_controls;
```

## 例：地域ごとの目標

このサンプルは1つの地域を返します。クエリを実行して Rows を選び、region を Label、actual を Value、target を Goal に割り当てます。Higher is better と Progress bar を選びます。異なる目標を持つ実際のボードには、自分のデータから地域ごとに1行を返してください。

```sql
SELECT 'EMEA' AS region, 82 AS actual, 100 AS target;
```
