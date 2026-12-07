---
url: https://simpleasyty.com/simple-metadata/docs/template-information-asset-register/
language: en
---

SCHEMA TEMPLATES

# Information Asset Register

Inventory important information assets with enough context to assess ownership, sensitivity and review needs.

An organization cannot review information it has not identified. This template inventories datasets, documents, systems and services with owners, sensitivity, storage and review dates, giving security and privacy teams a starting point for oversight.

## Fields

An inventory is useful only when someone can identify an asset, understand its sensitivity and know where to find or review it. This structure brings those questions together.

| Field | Type | What it captures |
| --- | --- | --- |
| Asset name Required · Indexed | Text | Recognizable name for the information asset being inventoried. |
| Asset owner Required · Indexed | Confluence user | Person accountable for the information asset and its review. |
| Asset type Required · Indexed | Single choice | Kind of asset, for example a dataset, service or document. **Choices:** Information, System, Service, Dataset, Document |
| Business criticality Indexed | Single choice | Importance of the application or asset to business operations. **Choices:** Low, Medium, High, Critical |
| Classification Required · Indexed | Single choice | Sensitivity level used to handle and share the content appropriately. **Choices:** Public, Internal, Confidential, Restricted |
| Contains personal data Indexed | Yes / No | Marks whether the asset contains information about identifiable people. |
| Storage location Indexed | Text | Where the information asset is stored or hosted. |
| Retention Indexed | Single choice | Selected retention window for the information asset; it does not trigger deletion. **Choices:** 1 year, 3 years, 5 years, 7 years, Indefinite |
| Last review Indexed | Date | Date on which the record was last reviewed. |
