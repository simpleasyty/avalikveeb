---
url: https://simpleasyty.com/de/simple-metadata/docs/template-iso-27001-document-control/
language: de
---

SCHEMAVORLAGEN

# ISO 27001: Dokumentenlenkung

Versehen Sie Richtlinien und Verfahren mit einheitlichen Angaben zu Zuständigkeit, Freigabe und Prüfung.

ISO/IEC 27001 ist ein Rahmenwerk für das Management der Informationssicherheit. Richtlinien und Verfahren brauchen dabei klare Zuständigkeiten, Freigaben und regelmäßige Prüfungen. Diese Vorlage dokumentiert die Angaben neben Confluence-Seiten; ihre Nutzung allein stellt keine ISO-27001-Konformität her.

- [**ISO/IEC 27001 erklärt (ISO)** Überblick der Normungsorganisation zum Informationssicherheitsmanagement.](https://www.iso.org/standard/27001)

## Felder

Ein guter Dokumentenlenkungsdatensatz beantwortet drei Fragen auf einen Blick: Wer ist zuständig, ist die Fassung freigegeben und wann steht die nächste Prüfung an?

| Feld | Typ | Was es erfasst |
| --- | --- | --- |
| Document owner Pflichtfeld · Indexiert | Confluence-Benutzer | Für die Aktualität des Dokuments verantwortliche Person. |
| Control reference Indexiert | Text | Verweis von einem gelenkten Dokument auf eine interne oder normative Kontrolle. |
| Classification Indexiert | Einzelauswahl | Schutzstufe für angemessene Behandlung und Weitergabe der Inhalte. **Optionen:** Public, Internal, Confidential, Restricted |
| Status Pflichtfeld · Indexiert | Einzelauswahl | Aktuelle Phase des Arbeitsablaufs oder Lebenszyklus. **Optionen:** Draft, In Review, Approved, Retired |
| Approver | Confluence-Benutzer | Person, die Dokument oder Richtlinie prüft und freigibt. |
| Effective date Indexiert | Datum | Datum, ab dem das freigegebene Dokument oder die Richtlinie gilt. |
| Next review Indexiert | Datum | Termin für die nächste Prüfung von Dokument oder Richtlinie. |
| Version | Text | Versionskennung des Dokuments, unabhängig vom Seitenversionsverlauf. |
