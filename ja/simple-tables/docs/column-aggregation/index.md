---
url: https://simpleasyty.com/ja/simple-tables/docs/column-aggregation/
language: ja
---

列を設定

# グループ集計

各グループの行に集計結果を表示します。元の行はグループを開くと確認できます。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134742042)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## グループの集計を追加する

グループにする列を選び、次に集計する列を選びます。

- 1

### Grouping をオンにする

Simple Table マクロを編集し、Display で Grouping を有効にします。

- 2

### プレビューでグループを作る

Region などの列見出しにあるグループアイコンをクリックします。別の列見出しを選ぶと、2 段階目を追加できます。

- 3

### 集計する列を選ぶ

Columns を開き、売上など集計したい値が入った列を選びます。

- 4

### Grouping aggregation を選ぶ

Aggregations の Grouping aggregation メニューで集計方法を選びます。プレビューを確認してマクロを保存します。

## 集計方法を選ぶ

選べる項目は列のデータ型によって変わります。None を選ぶと、その列にはグループの集計結果を表示しません。

| 列の種類 | 集計方法 | グループ行に表示されるもの |
| --- | --- | --- |
| すべて | 件数 | グループ内の行数。 |
| すべて | 異なる値の数 | 選択した列に含まれる異なる値の数。 |
| Number | 合計 | 地域ごとの売上など、値の合計。 |
| Number | 平均 | グループ内の平均値。 |
| Number | 最小 / 最大 | グループ内の最小値または最大値。 |
| Enum | 値の一覧 | 各カテゴリーと件数。例: Open (2)、Done (1)。 |
| Enum | 最頻値 | 最も多いカテゴリーと件数。例: Open (2)。 |

## 表示結果の例

この売上を地域でグループ化し、売上列の集計に合計を選びます。

元のデータ (地域 / 売上)

北 / 120 · 北 / 80 · 南 / 50

グループ化した表示

北: 120 + 80 = 200。南: 50。

北のグループ行には 200、南には 50 が表示されます。北を開くと元の 120 と 80 の行を確認できます。

## テーブルで変わること

各グループ階層はそれぞれ集計されます。列ごとに異なる集計方法を使えます。グループ化も集計もしていない列は、グループ行に値を表示しません。元の行と値はグループを開くと確認できます。

関連するおすすめ

## テーブルをさらに整える

グループ化は行をまとめ、フッター集計は列の下部に集計値を表示します。

[**グループ化** 繰り返しの値を明確に展開できるセクションにします。](https://simpleasyty.com/ja/simple-tables/docs/grouping/)[**フッター集計** テーブルの末尾に全体の集計を表示します。](https://simpleasyty.com/ja/simple-tables/docs/footer-aggregation/)[**列のデータ型** 並べ替えやフィルターで値の意味のある順序を保ちます。](https://simpleasyty.com/ja/simple-tables/docs/data-type-column/)
