---
url: https://simpleasyty.com/ja/simple-db/docs/chart-examples/
language: ja
---

チャート

# Suggested Charts の実践例

小さな SQL データセットから、売上推移、カテゴリのランキング、構成比、分布、散布図を作ります。

## 小さな練習用テーブルを準備する

以下のステートメントを Studio で個別に実行するか、Run all でスクリプトを実行します。chart_sample_sales を作成し、6件のサンプルを挿入して、チャート用の列を選択します。未使用のテーブル名と、作成・書き込み権限のあるアカウントを使ってください。最後の SELECT が行を返したら New view → Chart を選びます。日付と指標は適切な型で保存されます。

```sql
CREATE TABLE chart_sample_sales (
  id INT PRIMARY KEY,
  sold_at DATE,
  region VARCHAR(16),
  channel VARCHAR(16),
  amount DECIMAL(10, 2),
  quantity INT
);

INSERT INTO chart_sample_sales
  (id, sold_at, region, channel, amount, quantity)
VALUES
  (1, '2026-01-05', 'North', 'Web', 120, 2),
  (2, '2026-01-12', 'South', 'Store', 80, 1),
  (3, '2026-02-03', 'North', 'Store', 180, 3),
  (4, '2026-02-18', 'South', 'Web', 100, 2),
  (5, '2026-03-07', 'North', 'Web', 240, 4),
  (6, '2026-03-21', 'South', 'Store', 160, 2);

SELECT sold_at, region, channel, amount, quantity
FROM chart_sample_sales;
```

## 1. 売上の推移を見る

Suggested で金額の推移に関する提案を探します。提案は結果によって変わります。表示されない場合は Data → Group by → sold_at → Month と Values → amount → Sum を設定します。Chart で Line を選び、期間を X、合計を Y に割り当てます。

月別金額は1月200、2月280、3月400、合計880です。プレビューテーブルで確認してください。Style で「月別サンプル売上」などのタイトルと適切な数値書式を設定します。

## 2. 地域を比較して元の行を確認する

地域別金額の提案を選ぶか、region でグループ化し amount を合計します。Bar を選び、合計を降順にします。North は540、South は340です。プレビューテーブルの North を展開すると、集計元の3件を確認できます。

地域が多い場合は、降順にした後で Only top N を設定します。残りも集計に含めたい場合は Other を残します。売上ではなく観測数を比較するなら Count of rows に変更します。両地域とも3件です。

## 3. チャネルの構成比を比較する

region、channel の順でグループ化し、amount を合計します。Stacked bar は地域の合計とチャネルの寄与を比較できます。合計規模の違いを除いて割合を比較するには 100% stacked bar を使います。

North は Web が360、Store が180、South は Web が100、Store が240です。100% 表示では地域の棒が同じ長さになります。元の金額はテーブルで確認できます。Donut で Slices = channel、Rings = region にすると、別の適合する表示を試せます。

## 4. 金額の分布を調べる

Data で amount を値そのものではなく範囲でグループ化し、Count of rows を選びます。業務上必要なしきい値に合わせて境界を調整します。Bar で各範囲の観測数を比較します。

特に境界付近のラベルと件数をテーブルで確認します。これは金額ごとの出現頻度を知る方法です。地域別に金額を合計することや、結合後に一意な注文を数えることとは異なります。

## 5. 数量と金額の関係を探る

関係を示す提案があれば選ぶか、集計グループと値を削除して Scatter を選びます。quantity を X、amount を Y に割り当てます。適合するカテゴリ分割が利用できる場合は、region を Split by に指定します。

各点は月の合計ではなく、サンプルの1件を表します。推移のビューと比較すると、問いに応じてデータの粒度が変わることがわかります。2,000件を超える場合は散布図のサンプリング注記を確認してください。

## 既存の SQL 集計を使う

月ごとに1行と合計がある結果では、月を X、合計を Y にします。Suggested は同じ集計の別の描き方を提案できます。Data で月の合計を再び合計する必要はありません。

独自の比率は、正しい粒度で分子と分母を SQL で計算します。たとえば数量が異なる場合、各行の単価を単純平均するのではなく、SUM(amount) / NULLIF(SUM(quantity), 0) で単位当たり売上を求めます。

## 役立つビューを保存して共有する

残したいチャートを Apply で適用し、サンプルクエリをわかりやすい名前で保存してから、Write 権限で結果ビューを保存します。詳細な Table ビューも残します。Simple DB マクロで保存済み Chart ビューを再利用し、ページを公開できます。

より大きなサンプルには Regional sales & VAT テンプレートのクエリとビューを利用できます。オブジェクト名には選択した接頭辞が使われる場合があるため、SQL を書く前にインストール済みの名前を確認してください。

- [Suggested Charts](https://simpleasyty.com/ja/simple-db/docs/suggested-charts/)

- [結果ビューの作成と管理](https://simpleasyty.com/ja/simple-db/docs/result-views/)

- [テンプレートを使う](https://simpleasyty.com/ja/simple-db/docs/templates/)
