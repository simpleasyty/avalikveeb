---
url: https://simpleasyty.com/ja/guides/track-document-reviews-with-metadata/
language: ja
---

Simple Metadata

# Confluence で文書レビュー台帳を作る

レビュー台帳は、対応が必要な文書とその元ページを示すものです。ページの最終更新日を内容確認の証拠とみなさず、レビューのための明示的なメタデータを使います。

作業の流れを作る  25 分の実践目安

## このガイドで作るもの

固定した基準日と状態フィルターによる一覧を作り、各文書ページへ移動できるようにします。

## 始める前に

- Simple Metadata、スキーマ作成権限、3 つのテスト文書の編集権限。

- Draft、Review、Approved の意味と、練習で使う明確な基準日。

## 具体例

3 件の文書。基準日は 2027-01-31

```
Page             status     reviewer   review_date
Security policy  Approved   Maya       2027-01-15
Access policy    Review     Noah       2027-01-10
Backup policy    Draft      Maya       2027-03-01
```

1

## レビューの運用を決める

誰が結果を入力し、Approved が何を意味し、review_date が次回期限を表すかを合意します。この例は次回レビュー日です。メタデータの状態だけで承認処理、リマインダー送信、Confluence 権限変更が実装されるわけではありません。

2

## 台帳のスキーマを作る

status を必須 Choice、reviewer を Confluence ユーザー参照、review_date を Date にします。status と日付をインデックス化し、担当者選択が必要なら reviewer も対象にします。日付の意味を説明に書き、スペースとユーザーの制限を確認します。

3

## 各文書で入力する

3 ページに Simple Metadata マクロを追加し、同じスキーマを使います。Maya と Noah には実際のテストユーザーを選び、例の値を入力します。ページ変更を公開して入力画面を開き直し、保存済みの値を確認します。

4

## レビュー待ち一覧を作る

Simple Metadata Report にページタイトル、status、reviewer、review_date を表示します。review_date が 2027-01-31 以下という固定条件を設定し、status を閲覧者向けに公開します。基準日を変えずに状態で絞り込めます。

5

## 業務の値とページ情報を区別する

基準日では Security policy と Access policy が該当し、Review を選ぶと Access policy のみになります。ページ所有者と最終更新日は追加のシステム列として役立ちますが、reviewer や次回レビュー日を置き換える情報ではありません。

6

## 次回日程と履歴を記録する

実際のレビュー完了後、状態と次回日付を明示的に更新します。レポートを更新し、以前の基準日の対象から外れることを確認します。Metadata の履歴で値の変更を確認できますが、ページ本文の版とメタデータのリビジョンは別の履歴です。

## 結果を確認する

- 基準日では 2 件、Review では Access policy のみになります。

- Access policy の review_date を 2027-03-01 にすると対象から外れます。

- 担当者がリンク先のページと、許可された履歴画面を開けます。

## 期待した結果にならない場合

### レビューした文書が一覧に残る

保存した次回日付と固定基準日を確認して更新します。Confluence のページステータスだけを変えてもメタデータの状態は変わりません。

### 通知が届かない

この手順はレビュー待ち一覧を作るものです。確認する運用、または別途設定した通知処理を用意してください。

## ドキュメントで詳しく確認

- [Confluence 参照](https://simpleasyty.com/ja/simple-metadata/docs/field-confluence-reference/)

- [レポートのフィルター](https://simpleasyty.com/ja/simple-metadata/docs/report-filters/)

- [メタデータの履歴](https://simpleasyty.com/ja/simple-metadata/docs/entries-and-history/)

- [レポートのシステム列](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/)

## この手順についての質問

**文書を編集するとレビュー完了になりますか？** 

いいえ。最終更新日はページ情報です。この手順では、レビュー状態と次回日付をメタデータへ明示的に登録します。
