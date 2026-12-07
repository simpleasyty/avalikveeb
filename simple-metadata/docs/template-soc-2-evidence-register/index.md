---
url: https://simpleasyty.com/simple-metadata/docs/template-soc-2-evidence-register/
language: en
---

SCHEMA TEMPLATES

# SOC 2 Evidence Register

Keep audit evidence tied to a control, a collection period and the people responsible for collecting and reviewing it.

SOC 2 examinations look at service-organization controls relevant to trust services criteria. Evidence may come from many pages, people and periods. This template makes each item identifiable and reviewable, so an audit team can see what was requested, collected and accepted; it does not perform an audit.

- [**About SOC 2 (AICPA)** Explore the SOC reporting framework and trust services criteria.](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services)

## Fields

An evidence request is only useful if the audit team can find the right material for the right period and see whether someone has reviewed it. This structure keeps that trail together.

| Field | Type | What it captures |
| --- | --- | --- |
| Control ID Required · Indexed | Text | Identifier of the audit control supported by the evidence. |
| Trust criteria Required · Indexed | Single choice | SOC 2 trust services category supported by the evidence. **Choices:** Security, Availability, Confidentiality, Processing integrity, Privacy |
| Evidence type Required · Indexed | Single choice | Form of the audit material being collected. **Choices:** Document, Screenshot, Record, Attestation |
| Evidence owner Required · Indexed | Confluence user | Person responsible for collecting and supplying the evidence. |
| Period | Text | Audit or reporting period covered by the evidence. |
| Evidence status Required · Indexed | Single choice | Stage of collection and review, from requested to accepted. **Choices:** Requested, Collected, Reviewed, Accepted |
| Reviewer | Confluence user | Person who checks the collected evidence. |
| Last reviewed Indexed | Date | Date on which the audit evidence was last reviewed. |
