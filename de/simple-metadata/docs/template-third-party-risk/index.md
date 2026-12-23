---
url: https://simpleasyty.com/de/simple-metadata/docs/template-third-party-risk/
language: de
---

SCHEMAVORLAGEN

# Risiken durch Drittanbieter

Behalten Sie Anbieterzugriff, Sicherheitsprüfung und Vertragsverlängerung in einem Datensatz im Blick.

Bedeutung, Datenzugriff und Sicherheitsstatus eines Anbieters können sich während der Vertragslaufzeit ändern. Diese Vorlage verbindet diese Informationen mit Zuständigkeit und Verlängerungstermin, damit Teams Lieferanten rechtzeitig prüfen können.

## Felder

Anbieterprüfungen sind nützlicher, wenn geschäftliche Bedeutung, Datenzugriff und anstehende Entscheidungen zusammen betrachtet werden. Diese Struktur bündelt diese Aspekte.

| Feld | Typ | Was es erfasst |
| --- | --- | --- |
| Vendor Pflichtfeld · Indexiert | Text | Anbieter des Dienstes oder der Anwendung. |
| Service Pflichtfeld · Indexiert | Text | Vom Anbieter erbrachte Leistung. |
| Criticality Pflichtfeld · Indexiert | Einzelauswahl | Bedeutung des Anbieters oder Dienstes für den Betrieb. **Optionen:** Low, Medium, High, Critical |
| Data access Indexiert | Einzelauswahl | Stufe oder Art der Informationen, auf die ein Anbieter zugreifen kann. **Optionen:** None, Internal, Confidential, Personal data |
| Risk level Pflichtfeld · Indexiert | Einzelauswahl | Gesamteinstufung des Anbieterrisikos. **Optionen:** Low, Medium, High, Critical |
| Security review Indexiert | Einzelauswahl | Fortschritt und Ergebnis der Sicherheitsprüfung des Anbieters. **Optionen:** Not started, In progress, Approved, Rejected |
| Contract owner Pflichtfeld · Indexiert | Confluence-Benutzer | Für Anbieterbeziehung und Vertrag verantwortliche Person. |
| Renewal date Indexiert | Datum | Nächster Verlängerungstermin des Anbietervertrags. |
