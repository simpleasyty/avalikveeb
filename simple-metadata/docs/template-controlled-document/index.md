---
url: https://simpleasyty.com/simple-metadata/docs/template-controlled-document/
language: en
---

SCHEMA TEMPLATES

# Controlled Document

Use one document record across teams to make approvals and review dates traceable even outside a specific framework.

Controlled documents need more than a file name: readers need to know which revision applies and who approved it. This general-purpose template supplies those checkpoints across policies, procedures and standards without tying the record to one framework.

## Fields

Before relying on a controlled document, readers need to know whether they have the right version and whether it has been approved. This structure makes those checks straightforward.

| Field | Type | What it captures |
| --- | --- | --- |
| Document ID Required · Indexed | Text | Stable identifier for the controlled document. |
| Document type Required · Indexed | Single choice | Category such as policy, procedure, standard or record. **Choices:** Policy, Procedure, Standard, Guideline, Record |
| Owner Required · Indexed | Confluence user | Person responsible for this risk, policy or document record. |
| Status Required · Indexed | Single choice | Current stage of the record's workflow or lifecycle. **Choices:** Draft, In Review, Approved, Retired |
| Approver | Confluence user | Person who reviews and signs off the document or policy. |
| Version | Text | Revision identifier of the document; separate from page version history. |
| Effective date Indexed | Date | Date from which the approved document or policy applies. |
| Review date Indexed | Date | Date planned for the next review of the risk, document or decision. |
