---
url: https://simpleasyty.com/ja/guides/migrate-page-properties-to-metadata/
language: ja
---

Simple Metadata

# Page Properties を構造化メタデータへ移行する

Page Properties には、レポートでは同じに見える表記や値の違いが含まれることがあります。まず 1 レポートと既知のページで試します。Simple Metadata はスキーマに沿ったレコードを取り込み、元の Confluence 内容を比較用に残せます。

さらに活用する  30 分の実践目安

## このガイドで作るもの

対象を確認したスキーマとレコード、検証済み Metadata Report、編集・閲覧先の切り替え計画を用意します。

## 始める前に

- Simple Metadata の管理画面と、元ページの読み取り権限。

- Page Properties Report、または既知のスペースとラベル。入力マクロを配置する場合はページ更新権限も必要です。

## 具体例

手作業でも照合できる小規模な移行対象

```
Source report: Project portfolio
Spaces: PROJECTS
Label: project-record
Properties: Status, Team, Budget
Pilot pages: Alpha, Beta, Gamma
```

1

## 移行元の対象を整理する

スペース、ラベル、対象 Page Properties ブロックと代表ページを記録します。Status、Team、Budget をページ間で比較してください。空欄、重複した項目名、数字に見える識別子にも注意します。自動推定は業務上の意味までは判断できません。

2

## 取り込みを開始する

Schemas の Import で Page Properties を選びます。元のレポートを探し、対象範囲を確認します。適したレポートがなければスペースとラベルを使います。最初は、各ページが含まれる理由を説明できる範囲に絞ってください。

3

## 推定されたスキーマを確認する

プレビューのサンプルページとフィールド対応を確認します。Budget が実際に数量なら Number にし、ステータスの表記を整えて必要な項目をインデックス化します。プレビューは定義推定のためのサンプルです。実処理は見えている行だけでなく、一致するキャンペーン全体をたどります。

4

## 入力マクロの配置を決める

確認画面で、取り込んだページへ入力マクロを配置するか決めます。配置には読み取りに加えて更新権限が必要です。選択したキャンペーンごとに別スキーマが作られるため、重複するレポートが自動で 1 スキーマに統合されるとは考えないでください。

5

## バックグラウンド処理を追う

処理を開始し、Processes で進捗、スキップ、失敗を確認します。検索件数をそのまま取り込み件数とみなさないでください。メタデータの取り込み後にマクロ配置だけ失敗する場合もあります。全キャンペーンをやり直す前に失敗した段階を確認します。

6

## レポートを切り替える前に照合する

取り込んだスキーマで Simple Metadata Report を作り、ページ名と値を元データと比較します。入力フォームの更新とフィルターも試します。元の Page Properties は残るため、今後どちらを更新するか合意し、照合完了後に閲覧先を切り替えます。

## 結果を確認する

- 取り込み対象が選択したレポートの範囲と一致します。

- 対象の各ページに期待した Status、Team、Budget が入っています。

- 読み取り専用の元ページでは、取り込みと入力マクロ配置を別々に確認します。

## 期待した結果にならない場合

### プレビューと実際の件数が違う

プレビューはサンプルです。範囲、権限、一致条件、スキップ、処理の診断を確認し、すぐに欠損と判断しないでください。

### 値はあるが入力マクロがない

配置オプションと実行者のページ更新権限を確認し、Processes の配置エラーを調べます。

## ドキュメントで詳しく確認

- [Page Properties の取り込み](https://simpleasyty.com/ja/simple-metadata/docs/page-properties/)

- [推定された型を確認](https://simpleasyty.com/ja/simple-metadata/docs/field-types/)

- [移行後レポートを作る](https://simpleasyty.com/ja/simple-metadata/docs/report-macro/)

- [権限](https://simpleasyty.com/ja/simple-metadata/docs/permissions/)

## この手順についての質問

**元の Page Properties マクロは削除されますか？** 

いいえ。元の Page Properties とレポートは残ります。データ検証後に、編集先と閲覧先の切り替えを別途計画してください。
