---
url: https://simpleasyty.com/de/simple-metadata/docs/template-application-portfolio/
language: de
---

SCHEMAVORLAGEN

# Anwendungsportfolio

Erstellen Sie ein durchsuchbares Anwendungsverzeichnis mit fachlicher und technischer Zuständigkeit, Kosten und Lebenszyklus.

Anwendungen haben oft unterschiedliche fachliche und technische Verantwortliche, Kosten und Ablösepläne. Diese Vorlage macht diese Beziehungen in einem Inventar sichtbar und hilft bei Sicherheitsprüfungen, Lebenszyklusänderungen und Ausgabenentscheidungen.

## Felder

Ein Anwendungsverzeichnis sollte mehr beantworten als „Welche Software haben wir?“. Diese Struktur verbindet jedes System mit Personen, Betriebsmodell und Zukunftsplanung.

| Feld | Typ | Was es erfasst |
| --- | --- | --- |
| Application Pflichtfeld · Indexiert | Text | Name der Anwendung in diesem Datensatz. |
| Business owner Pflichtfeld · Indexiert | Confluence-Benutzer | Fachlich verantwortliche Person für die Anwendung. |
| Technical owner Pflichtfeld · Indexiert | Confluence-Benutzer | Für den technischen Betrieb der Anwendung verantwortliche Person. |
| Business criticality Indexiert | Einzelauswahl | Bedeutung von Anwendung oder Informationswert für den Betrieb. **Optionen:** Low, Medium, High, Critical |
| Lifecycle status Pflichtfeld · Indexiert | Einzelauswahl | Ob die Anwendung geplant, aktiv oder in Ablösung ist. **Optionen:** Planned, Active, Sunset, Retired |
| Hosting model Indexiert | Einzelauswahl | Art der Bereitstellung oder des Hostings der Anwendung. **Optionen:** SaaS, Cloud, On-premises, Hybrid |
| Data classification Indexiert | Einzelauswahl | Schutzstufe der von der Anwendung verarbeiteten Informationen. **Optionen:** Public, Internal, Confidential, Restricted |
| Vendor Indexiert | Text | Anbieter des Dienstes oder der Anwendung. |
| Annual cost Indexiert | Zahl | Geschätzte jährliche Betriebskosten der Anwendung. |
| Last security review Indexiert | Datum | Datum der letzten Sicherheitsprüfung der Anwendung. |
| End-of-life date Indexiert | Datum | Geplantes oder bekanntes Ende der Anwendung. |
