---
url: https://simpleasyty.com/simple-metadata/docs/template-iso-27001-document-control/
language: en
---

SCHEMA TEMPLATES

# ISO 27001 Document Control

Apply a repeatable control record to policies and procedures so reviews, approvals and effective dates are easier to track.

ISO/IEC 27001 is a framework for managing information security. Policies and procedures need clear ownership, approval and periodic review in that process. This template records those document-control facts alongside your Confluence pages; using it alone does not establish ISO 27001 conformity.

- [**About ISO/IEC 27001 (ISO)** Read the standard setter's overview of information security management.](https://www.iso.org/standard/27001)

## Fields

A useful document-control record lets a reader answer three questions quickly: who is responsible, is this approved, and when should it be checked again?

| Field | Type | What it captures |
| --- | --- | --- |
| Document owner Required · Indexed | Confluence user | Person responsible for keeping the document current. |
| Control reference Indexed | Text | Reference connecting a controlled document to an internal or framework control. |
| Classification Indexed | Single choice | Sensitivity level used to handle and share the content appropriately. **Choices:** Public, Internal, Confidential, Restricted |
| Status Required · Indexed | Single choice | Current stage of the record's workflow or lifecycle. **Choices:** Draft, In Review, Approved, Retired |
| Approver | Confluence user | Person who reviews and signs off the document or policy. |
| Effective date Indexed | Date | Date from which the approved document or policy applies. |
| Next review Indexed | Date | Date when the document or policy should be reviewed again. |
| Version | Text | Revision identifier of the document; separate from page version history. |
