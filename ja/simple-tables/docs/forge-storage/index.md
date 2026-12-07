---
url: https://simpleasyty.com/ja/simple-tables/docs/forge-storage/
language: ja
---

保存とプライバシー

# Atlassian Store: Forge にテーブルデータを保存

Atlassian Store は静的なテーブルの行を Atlassian がホストする Forge ストレージに保存します。マクロは行をページや添付ファイルに埋め込まず、参照を保持します。

実際の動作を見る

英語の公開デモ · ログイン不要

[ライブデモを試す](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133332995)[すべてのデモ](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## テーブルの保存先を選ぶ

貼り付けたデータやアップロードしたデータのテーブルでは、「保存先」で行データの保存場所を選びます。利用できる方法は管理者が設定します。保存先を変えてもテーブルの機能は変わりません。

| 保存形式 | ソースの行の保存先 | 適した用途 |
| --- | --- | --- |
| ページ内容 | マクロ設定に埋め込み。上限は 100 KB。 | ページとともに保持する小さな静的データセット。 |
| [添付ファイル](https://simpleasyty.com/ja/simple-tables/docs/save-attachments/) | Confluence ページに添付されたファイル。 | ページやスペースのエクスポートに含めたいテーブルデータ。 |
| [Atlassian Store](https://simpleasyty.com/ja/simple-tables/docs/forge-storage/#editors-store) | Atlassian がホストする Forge ストレージ。1 テーブルあたり最大 5 MB。 | ページ本文や添付ファイルと分離して保持する静的な行。 |

## 管理者: サイトのポリシーを設定する

サイト設定では、編集者が選べる保存方法と、新しいテーブルに最初から選ばれる方法を指定します。

- 1

### アプリ → Simple Tables → 設定を開く

確認済みの Confluence 管理者だけがこのタブを管理できます。

- 2

### Atlassian Store を有効にする

編集者が使用できる方式を選択します。少なくとも 1 つは有効にする必要があります。有効な方式を先頭にドラッグすると既定値になります。

- 3

### 変更を保存する

ポリシーは今後の保存に適用されます。既存のテーブルは現在の保存先から読み込み続け、一括移行は行われません。

## 編集者: テーブルを Atlassian Store に保存する

貼り付けたデータやアップロードしたデータを、ページ本文や添付ファイルではなく Atlassian Store に保存する場合に選びます。

- 1

### 静的なテーブルを準備する

Simple Table マクロにデータを貼り付けるかアップロードし、テーブル設定に進みます。ライブ URL、Join、ネイティブテーブルのソースはこの保存先選択を使用しません。

- 2

### 保存形式 → Atlassian Store を選ぶ

セレクターはエディターのフッターにあります。管理者が有効にしており、シリアライズされたデータが 5 MB 以下の場合に選択できます。

- 3

### 送信して公開する

行が Forge に保存され、マクロから参照されます。表示 → コンテキストでデータ保存を有効にすると、ページネーションの横に保存先を表示できます。

## 機密とインコグニート

どちらも Atlassian Store を使用しますが、目的は異なります。データの扱い方に合ったガイドをご覧ください。

- [**Confidential** 機密を有効にすると保存先が Atlassian Store に固定されます。これは取り扱いラベルであり、アクセス制限ではありません。](https://simpleasyty.com/ja/simple-tables/docs/confidential-label/)

- [**Incognito** インコグニートも保存先を Atlassian Store に固定し、ページ編集権限のない閲覧者には保護された列や依存する式を送信しません。既存のテーブルにこの保護を適用するには再保存が必要です。](https://simpleasyty.com/ja/simple-tables/docs/incognito-mode/)

## プライバシーと保存上の制限

どの保存方法でも、テーブルの内容には氏名やメールアドレスなどの個人情報が含まれる場合があります。Atlassian Store はその内容を Atlassian インフラ内に保存し、Simpleasyty が運営する外部データストアには送信しません。

Forge ストレージはホストサイトのデータ所在地と Atlassian の暗号化ポリシーに対応します。分析では保存方式を記録できますが、テーブルの値や添付ファイルの内容は含めません。外部ソースや明示的な Rovo アクションには別のデータフローがあります。

### アクセス

Confluence のページ・スペース制限で閲覧者を制御し、書き込みにはページ編集権限が必要です。有効なダウンロード、コピー、スクリーンショットは引き続き可能です。

### コピー

コピーしたページやマクロは最初は同じ保存データを共有します。別のページで初めて保存すると独立したデータになります。

### エクスポート

Forge のソース行はページ本文や添付ファイルとしてページのエクスポートに含まれません。表示されたテーブルは引き続き閲覧できます。テーブルデータもエクスポートする場合は添付ファイルを選んでください。

### アンインストール

事前にエクスポートしてください。Atlassian はホストされたアプリデータを 28 日間保持しますが、再インストールでは自動復元されません。復旧にはアプリ開発者と Atlassian の対応が必要です。

ヒント

保存先を変更しても、以前の埋め込み内容、添付ファイル、ページ履歴、エクスポート済みコピーは消去されません。

## Atlassian の参考資料

以下の Atlassian の資料では、Forge によるアプリデータの保存場所と保護方法、アンインストール後の扱いを説明しています。

- [**Forge ストレージと暗号化** Atlassian が Forge のアプリデータを保存し保護する方法。](https://developer.atlassian.com/platform/forge/storage-reference/kvs/)

- [**Forge のデータ所在地** Forge ストレージと Atlassian サイトのデータ所在地の関係。](https://developer.atlassian.com/platform/forge/data-residency/)

- [**アンインストール後の保持** アンインストール後に Atlassian がアプリデータを保持する期間。](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)

データ保存

## 保存方式の確認を続ける

サイトのポリシーを選ぶ前に、ページ添付ファイル、機密ラベル、データフローを確認してください。

[**添付ファイルとして保存**](https://simpleasyty.com/ja/simple-tables/docs/save-attachments/)[**機密ラベル**](https://simpleasyty.com/ja/simple-tables/docs/confidential-label/)[**データの外部送信**](https://simpleasyty.com/ja/simple-tables/docs/data-egress/)
