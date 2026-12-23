---
url: https://simpleasyty.com/simple-metadata/docs/template-gdpr-processing-activity/
language: en
---

SCHEMA TEMPLATES

# GDPR Processing Activity

Structure a processing-activity record so privacy teams can find ownership, legal basis, data categories and review information.

The GDPR is the EU's general framework for protecting personal data. Article 30 addresses records of processing activities, making a structured account of purposes, people, data and recipients valuable for privacy governance. This template helps organize that work, but must be adapted and reviewed before use as a formal Article 30 record.

- [**What is the GDPR? (European Commission)** Understand the EU's data protection framework and its role.](https://commission.europa.eu/law/law-topic/data-protection_en)

- [**Read Article 30 (EUR-Lex)** See the regulation's requirements for records of processing activities.](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679)

## Fields

A processing record should make the activity understandable to someone reviewing it later: why it happens, whose data is involved, and what governance choices were made. This structure is a starting point for that discussion.

| Field | Type | What it captures |
| --- | --- | --- |
| Processing activity Required · Indexed | Text | Name of the personal-data processing operation. |
| Data controller Required · Indexed | Text | Organization or entity determining the purpose and means of processing. |
| Purpose | Text | Reason the personal data is processed. |
| Data subjects | Text | Groups of people whose personal data is processed. |
| Personal data categories | Text | Kinds of personal information used in the activity. |
| Legal basis Required · Indexed | Single choice | Legal ground recorded for the processing activity. **Choices:** Consent, Contract, Legal obligation, Vital interests, Public task, Legitimate interests |
| Recipients | Text | People or organizations to whom personal data is disclosed. |
| Retention period Indexed | Single choice | Selected period for keeping the data; it documents policy rather than deleting data. **Choices:** 1 year, 3 years, 5 years, 7 years, Indefinite |
| International transfer Indexed | Yes / No | Marks whether personal data is transferred internationally. |
| Data owner Required · Indexed | Confluence user | Person accountable for the data or processing activity. |
| DPIA required Indexed | Yes / No | Records whether a data protection impact assessment is needed. |
| Last review Indexed | Date | Date on which the record was last reviewed. |
