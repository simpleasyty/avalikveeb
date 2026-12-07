---
url: https://simpleasyty.com/simple-metadata/docs/template-data-classification/
language: en
---

SCHEMA TEMPLATES

# Data Classification

Label Confluence content consistently and make ownership, sensitivity and retention visible to the teams handling it.

People need a shared way to recognize which content contains sensitive or personal information. This template records classification, ownership and handling context on the page, making reviews and reports more consistent; it does not enforce access or retention policies by itself.

## Fields

Classification helps people make consistent handling decisions. Use this structure to give each page enough context for a reviewer to understand its sensitivity and retention expectations.

| Field | Type | What it captures |
| --- | --- | --- |
| Classification Required · Indexed | Single choice | Sensitivity level used to handle and share the content appropriately. **Choices:** Public, Internal, Confidential, Restricted |
| Data owner Required · Indexed | Confluence user | Person accountable for the data or processing activity. |
| Data type Required · Indexed | Single choice | Broad category of information being classified. **Choices:** Business, Customer, Employee, Financial, Technical |
| Personal data Indexed | Yes / No | Marks whether the classified content includes personal data. |
| Retention period Indexed | Single choice | Selected period for keeping the data; it documents policy rather than deleting data. **Choices:** 1 year, 3 years, 5 years, 7 years, Indefinite |
| Data residency Indexed | Single choice | Selected geographic scope for where the data is kept. **Choices:** Local, Regional, Global |
| Regulatory scope Indexed | Single choice | Regulation or framework relevant to the classified data. **Choices:** None, GDPR, HIPAA, PCI DSS, Other |
