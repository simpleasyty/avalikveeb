---
url: https://simpleasyty.com/ja/simple-metadata/docs/template-soc-2-evidence-register/
language: ja
---

スキーマテンプレート

# SOC 2 証跡台帳

監査証跡を管理策、対象期間、収集・確認担当者と結び付けます。

SOC 2 の検証は、トラストサービス基準に関わるサービス組織の統制を対象とします。証跡は複数のページ、担当者、期間に分散しがちです。このテンプレートで依頼、収集、受理の状況を整理できますが、監査そのものを実施するものではありません。

- [**SOC 2 について (AICPA)** SOC の報告制度とトラストサービス基準を確認する。](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services)

## フィールド

監査証跡は、対象期間の資料を見つけられ、確認状況も分かってこそ役立ちます。この構成は、その経過を一つにつなぎます。

| フィールド | 種類 | 記録する内容 |
| --- | --- | --- |
| Control ID 必須 · インデックス対象 | テキスト | 証跡が対応する監査管理策の識別子。 |
| Trust criteria 必須 · インデックス対象 | 単一選択 | 証跡が対応する SOC 2 のトラストサービス区分。 **選択肢:** Security, Availability, Confidentiality, Processing integrity, Privacy |
| Evidence type 必須 · インデックス対象 | 単一選択 | 収集する監査資料の種類。 **選択肢:** Document, Screenshot, Record, Attestation |
| Evidence owner 必須 · インデックス対象 | Confluence ユーザー | 証跡の収集と提出を担当する人。 |
| Period | テキスト | 証跡が対象とする監査期間や報告期間。 |
| Evidence status 必須 · インデックス対象 | 単一選択 | 依頼から受理までの証跡収集・確認の進捗。 **選択肢:** Requested, Collected, Reviewed, Accepted |
| Reviewer | Confluence ユーザー | 収集した証跡を確認する担当者。 |
| Last reviewed インデックス対象 | 日付 | 監査証跡を最後に確認した日付。 |
