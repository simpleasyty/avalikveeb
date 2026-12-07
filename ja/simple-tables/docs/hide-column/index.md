---
url: https://simpleasyty.com/ja/simple-tables/docs/hide-column/
language: ja
---

列を設定

# 列を非表示にする

公開テーブルの表示から列を除いても、Simple Table マクロの設定には残せます。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133234690)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## 列を非表示にする

閲覧者に見せない列の表示設定を変更します。

- 1

### Columns を開く

Simple Table マクロを編集し、Columns タブを選びます。

- 2

### 表示をオフにする

対象の列を開き、Column details の Visible / On をクリックします。Hidden / Off に変わります。

- 3

### 確認して保存する

プレビューから列が消えたことを確認し、マクロを保存します。

## 再表示する

Columns で同じ列を開き、Hidden / Off をクリックします。Visible / On に戻ります。プレビューを確認して保存してください。

## 見やすいレポート

レポートに、閲覧者には不要な内部用の列が含まれている例です。

### 変更前

ステータス · 担当者 · 内部 ID · 確認メモ

### 変更後

ステータス · 担当者

## データは残ります

列を非表示にしても、このテーブルでの見た目が変わるだけで、列や元の値は削除されません。表示設定は機密データの保護には使えません。アクセス制御には Confluence の権限または Incognito mode を使ってください。

Simple Table with Body では、ページ編集中に Confluence が元のネイティブテーブルを表示する場合があります。非表示の列がないインタラクティブなテーブルは、Simple Tables のプレビューか公開ページで確認してください。

関連するおすすめ

## 列をさらに整える

表示列の並べ替え、見出しの変更、アクセス制御を確認できます。

[**列の並べ替え** 閲覧者が期待する場所に重要なフィールドを配置します。](https://simpleasyty.com/ja/simple-tables/docs/column-reordering/)[**この設定について詳しく確認します。** 詳しく見る](https://simpleasyty.com/ja/simple-tables/docs/rename-heading/)[**Incognito モード** 編集者専用の詳細を閲覧者表示から除外します。](https://simpleasyty.com/ja/simple-tables/docs/incognito-mode/)
