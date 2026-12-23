---
url: https://simpleasyty.com/ja/guides/build-project-portfolio-with-metadata/
language: ja
---

Simple Metadata

# ページのメタデータからプロジェクト一覧を作る

各チームが自分のプロジェクトページを管理し、共通の項目に回答する形なら、一覧も維持しやすくなります。Simple Metadata でフィールドを一度定義し、プロジェクトの本文と同じ場所で値を入力すれば、中央の表へ転記せずにレポートを作れます。

使い始める  30 分の実践目安

## このガイドで作るもの

3 つのプロジェクトページを 1 つのレポートにまとめます。Open を選ぶと Alpha と Gamma が表示され、値の更新は各ページで行えます。

## 始める前に

- Simple Metadata がインストールされ、Global Page を開いてスキーマを作成できること。

- 編集できる 3 つの Confluence ページと、公開結果を確認する閲覧者アカウント。

## 具体例

3 つのプロジェクトページに入力する値

```
Page    status   team       budget
Alpha   Open     Platform   1200
Beta    Done     Platform    800
Gamma   Open     Support     400
```

1

## レコードとフィールドを決める

1 プロジェクトページを 1 レコードとし、名前には既存のページタイトルを使います。status は Open と Done の Choice、team は Text または Choice、budget は Number にします。プロジェクトごとに別スキーマを作らず、共通の意味を保ちます。

2

## プロジェクトスキーマを作る

Apps → Simple Metadata → Schemas で新規スキーマを作ります。3 フィールドを追加して status を必須にし、絞り込みに使う status や team をインデックス化します。作成前に、ページやユーザーの利用制限も確認してください。

3

## 作業するページで値を入力する

Alpha を編集し、Simple Metadata マクロを挿入してスキーマを選びます。マクロを保存してページを公開し、入力フォームで例の値を登録します。同じスキーマを Beta と Gamma にも使います。同一ページ・同一スキーマのマクロを追加しても、別プロジェクトのレコードにはなりません。

4

## レポートページを作る

別ページに Simple Metadata Report マクロを挿入します。スキーマを選び、プロジェクトの各フィールドとページタイトルを列に追加します。status を閲覧者向けのフィルターにして Open と Done を選べるようにします。固定フィルターは閲覧者の選択とは別に対象を制限するため、この例では空にします。

5

## 公開して閲覧対象を確認する

マクロを保存して公開し、Open を試します。フィルターを解除するとアクセス可能な全件に戻ります。Load more がある場合は追加読み込みを行ってから全体件数を判断します。想定する閲覧者でも試してください。レポートは制限された元ページへのアクセスを付与しません。

6

## スキーマと値を分けて管理する

プロジェクトの値は入力フォームから更新します。共通の定義を変える必要があるときだけスキーマを更新し、既存データの整合処理を確認します。メタデータの status は独立した値であり、Confluence のページステータスやページ所有者とは別です。

## 結果を確認する

- 全件では Alpha、Beta、Gamma、Open では Alpha と Gamma が表示されます。

- Alpha の budget を入力フォームで変更し、レポート更新後の値を確認します。

- 元ページを読めないユーザーが、レポートによって追加のアクセスを得ないことを確認します。

## 期待した結果にならない場合

### 入力用のスキーマが見つからない

ページとユーザーに対するスペース、ラベル、グループ制限と、Confluence の編集権限を確認します。

### status を閲覧者フィルターにできない

スキーマで status をインデックス化し、必要な整合処理やインデックス保守の完了後に再確認します。

## ドキュメントで詳しく確認

- [スキーマを作る](https://simpleasyty.com/ja/simple-metadata/docs/create-schema-scratch/)

- [ページで入力する](https://simpleasyty.com/ja/simple-metadata/docs/capture-macro/)

- [固定・閲覧者フィルター](https://simpleasyty.com/ja/simple-metadata/docs/report-filters/)

- [スキーマの権限](https://simpleasyty.com/ja/simple-metadata/docs/permissions/)

## この手順についての質問

**レポートをコピーすれば閲覧権限を渡せますか？** 

いいえ。通常のレポートは元ページとスキーマのアクセスを確認します。必要な権限は通常の権限設定で付与してください。
