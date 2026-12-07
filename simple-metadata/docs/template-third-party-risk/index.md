---
url: https://simpleasyty.com/simple-metadata/docs/template-third-party-risk/
language: en
---

SCHEMA TEMPLATES

# Third-Party Risk

Create one view of vendor exposure, security review and renewal so important supplier decisions are easier to follow.

A vendor's importance, access to data and security-review status can change while a contract remains in place. This template brings those facts together with ownership and renewal dates so teams can review suppliers before decisions become urgent.

## Fields

Supplier reviews are more useful when the business importance of a service sits beside its data exposure and upcoming decisions. This structure keeps those considerations in one place.

| Field | Type | What it captures |
| --- | --- | --- |
| Vendor Required · Indexed | Text | Supplier of the service or application. |
| Service Required · Indexed | Text | Service delivered by the vendor to the organization. |
| Criticality Required · Indexed | Single choice | How important the vendor or service is to operations. **Choices:** Low, Medium, High, Critical |
| Data access Indexed | Single choice | Level or category of information a vendor can access. **Choices:** None, Internal, Confidential, Personal data |
| Risk level Required · Indexed | Single choice | Overall severity assigned to the vendor risk. **Choices:** Low, Medium, High, Critical |
| Security review Indexed | Single choice | Progress and outcome of the vendor's security assessment. **Choices:** Not started, In progress, Approved, Rejected |
| Contract owner Required · Indexed | Confluence user | Person responsible for the vendor relationship and contract. |
| Renewal date Indexed | Date | Date of the vendor contract's next renewal. |
