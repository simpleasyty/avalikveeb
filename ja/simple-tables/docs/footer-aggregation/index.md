---
url: https://simpleasyty.com/ja/simple-tables/docs/footer-aggregation/
language: ja
---

列を設定

# フッター集計

テーブル末尾に集計を表示します。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134676506)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## フッターの要約を追加する

テーブルの下部に表示したい計算を、対象の列で選択します。

- 1

### 列を開く

マクロを編集し、列タブに移動します。

- 2

### 集計する列を展開する

合計、件数、または別の要約を表示したい列をクリックします。

- 3

### Footer aggregation を選択する

Aggregations の Footer aggregation メニューから関数を選択します。プレビューにはテーブルの下に結果がすぐに表示されます。最後にページを保存または公開します。

## 集計方法を選ぶ

選べる項目は列のデータ型によって変わります。

| 列の種類 | 関数 | フッターに表示されるもの |
| --- | --- | --- |
| すべて | Count | 現在の結果に含まれる行数。 |
| すべて | Count distinct | 空欄を除いた異なる値の数。 |
| Number | Sum / Average | 数値の合計または平均。 |
| Number | Min / Max | 最小値または最大値。 |
| Enum | Values / Mode | カテゴリーごとの件数または最頻値。 |

## 例: 売上の合計

売上列で Sum を選びます。元の行はそのまま利用できます。

売上の値

120 · 80 · 50

フッターの合計

250

## フッターの動作

集計は表示を変えますが、元のデータは変更しません。

### 現在の結果

フィルターと検索の後、現在の結果に含まれる行に合わせて再計算されます。

### 列ごとに一つ

列ごとに異なる関数を選べます。例: 売上には Sum、注文には Count。

### 元の値

計算結果はフッターに追加され、データ行は変更されません。

関連するおすすめ

## 関連する設定を組み合わせる

テーブル末尾に集計を表示します。

[**列の集計** グループ化したデータに合計、件数、その他の集計を表示します。](https://simpleasyty.com/ja/simple-tables/docs/column-aggregation/)[**フィルター** 表示に含める行を絞り込みます。](https://simpleasyty.com/ja/simple-tables/docs/filters/)[**列のデータ型** 並べ替えやフィルターで値の意味のある順序を保ちます。](https://simpleasyty.com/ja/simple-tables/docs/data-type-column/)
