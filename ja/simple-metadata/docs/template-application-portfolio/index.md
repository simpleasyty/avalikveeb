---
url: https://simpleasyty.com/ja/simple-metadata/docs/template-application-portfolio/
language: ja
---

スキーマテンプレート

# アプリケーションポートフォリオ

業務・技術担当、費用、ライフサイクルを結び付けたアプリケーション台帳を作ります。

アプリケーションには業務担当と技術担当が別に存在し、費用や廃止計画も異なります。このテンプレートはそれらを一つの台帳で見えるようにし、セキュリティ審査、ライフサイクル変更、支出判断を支えます。

## フィールド

アプリケーション台帳は「どんなソフトウェアがあるか」以上の問いに答えるべきです。この構成はシステムを担当者、運用形態、将来計画につなげます。

| フィールド | 種類 | 記録する内容 |
| --- | --- | --- |
| Application 必須 · インデックス対象 | テキスト | この記録の対象となるアプリケーション名。 |
| Business owner 必須 · インデックス対象 | Confluence ユーザー | アプリケーションの業務面に責任を持つ担当者。 |
| Technical owner 必須 · インデックス対象 | Confluence ユーザー | アプリケーションの技術運用に責任を持つ担当者。 |
| Business criticality インデックス対象 | 単一選択 | 業務運営にとってのアプリケーションや資産の重要度。 **選択肢:** Low, Medium, High, Critical |
| Lifecycle status 必須 · インデックス対象 | 単一選択 | アプリケーションが計画中、稼働中、廃止段階、廃止済みのどれに当たるか。 **選択肢:** Planned, Active, Sunset, Retired |
| Hosting model インデックス対象 | 単一選択 | アプリケーションのホスティングや提供形態。 **選択肢:** SaaS, Cloud, On-premises, Hybrid |
| Data classification インデックス対象 | 単一選択 | アプリケーションが扱う情報の機密区分。 **選択肢:** Public, Internal, Confidential, Restricted |
| Vendor インデックス対象 | テキスト | サービスやアプリケーションの提供元。 |
| Annual cost インデックス対象 | 数値 | アプリケーションの年間運用費用の見積もり。 |
| Last security review インデックス対象 | 日付 | アプリケーションを最後にセキュリティ評価した日付。 |
| End-of-life date インデックス対象 | 日付 | アプリケーションの廃止予定日または確定日。 |
