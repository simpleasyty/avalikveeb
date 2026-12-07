---
url: https://simpleasyty.com/ja/simple-tables/docs/text-columns/
language: ja
---

列を設定

# テキスト列

名前、説明、ID、数値や日付ではなく文字として扱う値には Text を選びます。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134479907)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## データ型を Text にする

名前、説明、文字をそのまま保持したい ID などには Text を選びます。

- 1

Simple Table マクロを編集し、列タブを開きます。

- 2

列を選び、表示 → Data type で Text を指定します。

- 3

プレビューを確認して保存します。00123 のような ID は先頭のゼロを保てます。

## Text configuration: リンクの開き方

Data type に Text を選ぶと、その下に Text configuration が表示されます。Open links in には 2 つの選択肢があります。

### New tab

既定の設定です。検出したリンクを新しいブラウザータブで開きます。

### Same window

検出したリンクを現在のブラウザーウィンドウで開きます。

## 検出されるリンク

セルには通常の文章とリンクを混在させられます。URL、Markdown リンク、HTML リンクに加え、mailto: と tel: も認識します。他のプロトコルは通常のテキストとして表示します。

## 例

URL

https://example.com

Markdown

[計画](https://example.com/plan)

HTML リンク

<a href="https://example.com/plan">計画</a>

リンクの開き方を変えても、ナビゲーション以外には影響しません。テキスト値は検索、フィルター、並べ替えに使えます。

関連するおすすめ

## その他の列設定

テキストスタイル、配置、色、表示にはそれぞれ専用のガイドがあります。

[**この設定について詳しく確認します。** 詳しく見る](https://simpleasyty.com/ja/simple-tables/docs/style-and-alignment/)[**この設定について詳しく確認します。** 詳しく見る](https://simpleasyty.com/ja/simple-tables/docs/column-colors/)[**列を隠す** 表示するテーブルを意図したコンテキストに集中させます。](https://simpleasyty.com/ja/simple-tables/docs/hide-column/)
