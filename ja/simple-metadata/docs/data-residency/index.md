---
url: https://simpleasyty.com/ja/simple-metadata/docs/data-residency/
language: ja
---

保存とプライバシー

# データ所在地

Metadata の Atlassian ホストのアプリデータが置かれる場所。

## Confluence サイトの所在地に従う

Simple Metadata はスキーマ、メタデータ、インデックス、履歴をアプリの Forge ストレージに保存します。Forge ストレージはホストする Atlassian サイトのデータ所在地に従います。Metadata に独自のリージョン選択はありません。

## ページに含まれるもの

Confluence ページには入力またはレポートのマクロと設定が含まれます。メタデータの値はページとスキーマに紐付けられたアプリの Forge ストレージにあり、ページ本文には埋め込まれません。

## ダウンロードしたエクスポート

管理者はスキーマ、メタデータ、履歴を含む JSON または YAML パッケージをエクスポートできます。ダウンロードしたコピーには、Forge ストレージ外での組織の保存・共有ルールが適用されます。
