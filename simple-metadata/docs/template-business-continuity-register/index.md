---
url: https://simpleasyty.com/simple-metadata/docs/template-business-continuity-register/
language: en
---

SCHEMA TEMPLATES

# Business Continuity Register

Record recovery expectations for critical services and give continuity owners a consistent basis for planning and testing.

Continuity planning starts by agreeing which services matter and how much interruption or data loss is acceptable. This template records those objectives with recovery ownership, plans and test dates, so teams can compare expectations with their exercises.

## Fields

Recovery targets need to be specific enough to test. Use this structure to connect business expectations to an accountable plan and a schedule of exercises.

| Field | Type | What it captures |
| --- | --- | --- |
| Business service Required · Indexed | Text | Critical service whose continuity and recovery are being planned. |
| Service owner Required · Indexed | Confluence user | Person accountable for the business service. |
| Criticality Required · Indexed | Single choice | How important the vendor or service is to operations. **Choices:** Low, Medium, High, Critical |
| Maximum tolerable downtime Indexed | Number | Longest interruption the business can tolerate; define the unit in your process. |
| RTO Required · Indexed | Number | Recovery time objective: target time to restore the service; define the unit. |
| RPO Required · Indexed | Number | Recovery point objective: maximum acceptable data loss window; define the unit. |
| Recovery owner Required · Indexed | Confluence user | Person responsible for coordinating recovery. |
| Recovery plan | Text | Reference or description of the steps for restoring the service. |
| Last test date Indexed | Date | Date when the recovery plan was last tested. |
| Next test date Indexed | Date | Planned date for the next recovery exercise. |
