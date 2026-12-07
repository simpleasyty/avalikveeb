---
url: https://simpleasyty.com/ja/simple-metadata/docs/forge-storage/
language: ja
---

保存とプライバシー

# Forge での保存

Metadata のデータが Forge SQL と Forge KVS のどちらに置かれるか。

## Forge SQL

現在のスキーマ、ページとスキーマごとの現在のメタデータ、レポートフィルター用の選択されたインデックス値は Forge SQL に保存されます。バックグラウンドジョブもアプリのストレージを使います。Forge は Atlassian のインフラ内でアプリのインストールごとにストレージを用意します。

## Forge KVS

以前のメタデータの値は Forge KVS のスナップショットとして保存されます。スキーマの改訂は別に保持され、過去のメタデータを当時の定義で解釈できます。

## 保存先はアプリが管理する

Metadata にはメタデータごとの保存先選択はありません。静的な Simple Tables と異なり、編集者はページ内容、添付ファイル、Forge ストレージを選べません。メタデータは Confluence ページとスキーマに紐付きます。
