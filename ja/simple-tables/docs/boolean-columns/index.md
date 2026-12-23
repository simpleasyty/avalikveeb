---
url: https://simpleasyty.com/ja/simple-tables/docs/boolean-columns/
language: ja
---

列を設定

# 真偽値列

有効、承認済み、完了などの真偽値には Boolean を選びます。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134119435)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Boolean を選ぶ

はい・いいえの値を持つ列を指定し、プレビューでアイコンを確認します。

- 1

Simple Table マクロを編集し、列タブを開きます。

- 2

列を選び、表示 → Data type で Boolean を指定します。

- 3

プレビューを確認して保存します。Boolean のセルにはチェック済みまたは未チェックのアイコンが表示されます。

補足

Boolean には専用の書式設定パネルはありません。値はテーブルのフィルターに利用できます。

## テーブルでの表示

Boolean は元の単語の代わりに、チェックあり・なしのアイコンを表示します。

| 元の値 | 表示 |
| --- | --- |
| true / yes | ☑ チェックあり |
| false / no | ☐ チェックなし |
| 1 | ☑ チェックあり |
| 0 または空欄 | ☐ チェックなし |

読み込んだテキストでは、大文字と小文字を区別せず「yes」「no」「true」「false」を認識します。それ以外の空でないテキストもチェックありと表示される場合があるため、別の単語を使うデータはプレビューで確認してください。
