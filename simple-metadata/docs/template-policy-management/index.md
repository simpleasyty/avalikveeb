---
url: https://simpleasyty.com/simple-metadata/docs/template-policy-management/
language: en
---

SCHEMA TEMPLATES

# Policy Management

Manage policies as a portfolio with clear ownership, approval status and scheduled review, rather than relying on page titles alone.

A policy that exists only as a page can be hard to distinguish from a draft or an outdated version. This template adds a consistent owner, approval state and review schedule, helping teams find policies that need attention before readers rely on them.

## Fields

Policies become easier to trust when their current standing is visible. Use this structure to separate work in progress from approved guidance and to spot what needs review.

| Field | Type | What it captures |
| --- | --- | --- |
| Policy type Required · Indexed | Single choice | Kind of policy, such as security or privacy. **Choices:** Corporate, Security, Privacy, Operational |
| Owner Required · Indexed | Confluence user | Person responsible for this risk, policy or document record. |
| Department Indexed | Text | Team or organizational unit responsible for the policy. |
| Classification Indexed | Single choice | Sensitivity level used to handle and share the content appropriately. **Choices:** Public, Internal, Confidential, Restricted |
| Status Required · Indexed | Single choice | Current stage of the record's workflow or lifecycle. **Choices:** Draft, In Review, Approved, Retired |
| Approver | Confluence user | Person who reviews and signs off the document or policy. |
| Effective date Indexed | Date | Date from which the approved document or policy applies. |
| Review cycle Indexed | Single choice | Planned frequency for reviewing the policy. **Choices:** Quarterly, Semi-annually, Annually |
| Next review Indexed | Date | Date when the document or policy should be reviewed again. |
