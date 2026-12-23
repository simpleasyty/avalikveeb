---
url: https://simpleasyty.com/ja/simple-tables/docs/table-colors/
language: ja
---

表示を調整

# テーブルの色

ヘッダーから集計行まで、テーブル全体に落ち着いた一貫性のある色を設定します。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134414412)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## 色を設定できる 6 つの領域

Header は列名の背景を、Odd rows と Even rows は行の背景を、Borders は罫線を設定します。Group rows と Totals row は、グループ化またはフッター集計で作られた要約にだけ適用されます。

| 領域 | 設定する内容 |
| --- | --- |
| Header | 列名の背景 |
| Odd rows | 主なデータ行の背景 |
| Even rows | 交互のデータ行の背景 |
| Borders | 罫線の色 |
| Group rows | グループ化で作成される行 |
| Totals row | 計算値を含むフッター行 |

Column colors は別の設定です。テーブル構造ではなく、Columns > Display で特定の列を設定します。

## Atlassian のカラーパレット

Table colors は個別のフィールドではなく、テーブル全体の構造を調整します。Atlassian の背景パレットでは 9 列 × 4 行の 36 色から選べ、変更はすぐにプレビューへ反映されます。

まずテーブル全体には控えめな色を選びます。集計行やグループ化されたセクションなど、意味を伝える必要がある場合にだけ強い色を使うと効果的です。

列はグレー、青、ティール、緑、ライム、オレンジ、赤、マゼンタ、紫の順に並び、行ごとに強調度が増します。グリッド下の「既定」は、必須の色では白を選択し、任意の集計色では個別指定を解除してテーブルの色に戻します。保存済みの色は保持されます。

自動設定のテーブル文字色と見出しアイコンは、不透明な背景に合わせて調整されます。明示的な文字色指定と、保持する Confluence の文字色は維持されます。

## テーブルの色を設定する

閲覧者がテーブルを見やすく区別できる部分だけを編集します。

- 1

### Formatting を開く

マクロを編集し、Formatting タブに移動します。

- 2

### Table colors を見つける

Table colors の中で、変更したい部分のカラーピッカーを開きます。

- 3

### 部分と色を選ぶ

Header、Odd rows、Even rows、Borders に Atlassian パレットから色を選びます。プレビューはすぐに更新されます。

- 4

### 集計を必要に応じて強調する

Summary rows では Group rows と Totals row を個別に色付けできます。これらの色は、対応するグループ化またはフッター集計がある場合にのみ表示されます。

- 5

### 確認して保存する

プレビューでコントラストと読みやすさを確認します。適切ならページを保存または公開します。

ヒント

色を 1 つ選ぶと、他の現在のテーマ設定を保持したままテーマは Custom colors になります。変更ごとにプレビューを確認しながら進めてください。

## Reset colors で実際に戻る内容

Reset colors はすべての個別テーブル色を削除し、Table theme を Default に戻します。

### Compact / Comfortable

以前に Compact または Comfortable を選んでいた場合は、リセット後にもう一度そのテーマを選びます。

### 元のデータ

この操作でソースデータ、列の値、数式、フィルター、並べ替えは変わりません。

## 例: プロジェクトレポートを見やすくする

PMO チームが複数チームのタスクを含むテーブルを公開しています。

変更前

すべての行が同じに見えるため、長いリストでは行を追いにくく、下部の集計も目立ちません。

変更後

チームは Header と行に控えめな色を設定し、Totals row を軽く強調します。テーブルは落ち着いたまま、状態と全体の結果をより早く確認できます。

関連するおすすめ

## ほかの書式設定と組み合わせる

必要に応じて密度や個別列を調整し、テーブル全体の色を増やしすぎないようにします。

[**この設定について詳しく確認します。** 詳しく見る](https://simpleasyty.com/ja/simple-tables/docs/column-colors/)[**この設定について詳しく確認します。** 詳しく見る](https://simpleasyty.com/ja/simple-tables/docs/layout-and-spacing/)[**フッター集計** テーブルの末尾に全体の集計を表示します。](https://simpleasyty.com/ja/simple-tables/docs/footer-aggregation/)
