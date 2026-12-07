---
url: https://simpleasyty.com/simple-metadata/docs/template-application-portfolio/
language: en
---

SCHEMA TEMPLATES

# Application Portfolio

Build a searchable inventory of applications that connects business ownership, technology, cost and lifecycle.

Applications often have different business and technical owners, costs and retirement plans. This template makes those relationships visible in one inventory, helping teams prioritize security reviews, lifecycle changes and spending decisions.

## Fields

An application inventory should help answer more than “what software do we have?” Use this structure to connect each system to its people, operating model and future plans.

| Field | Type | What it captures |
| --- | --- | --- |
| Application Required · Indexed | Text | Name of the application represented by this record. |
| Business owner Required · Indexed | Confluence user | Business-side person accountable for the application. |
| Technical owner Required · Indexed | Confluence user | Person accountable for the application's technical operation. |
| Business criticality Indexed | Single choice | Importance of the application or asset to business operations. **Choices:** Low, Medium, High, Critical |
| Lifecycle status Required · Indexed | Single choice | Whether an application is planned, active, being retired or retired. **Choices:** Planned, Active, Sunset, Retired |
| Hosting model Indexed | Single choice | How the application is hosted or delivered. **Choices:** SaaS, Cloud, On-premises, Hybrid |
| Data classification Indexed | Single choice | Sensitivity of the information processed by an application. **Choices:** Public, Internal, Confidential, Restricted |
| Vendor Indexed | Text | Supplier of the service or application. |
| Annual cost Indexed | Number | Estimated yearly cost of running the application. |
| Last security review Indexed | Date | Date of the application's most recent security assessment. |
| End-of-life date Indexed | Date | Planned or known retirement date of the application. |
