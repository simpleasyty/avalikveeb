---
url: https://simpleasyty.com/de/simple-metadata/docs/template-architecture-decision-record/
language: de
---

SCHEMAVORLAGEN

# Architekturentscheidung

Halten Sie wichtige technische Entscheidungen auffindbar, auch wenn Systeme oder Teams wechseln.

Architekturentscheidungen verlieren ihren Kontext, wenn sich Systeme und Teams ändern. Diese Vorlage hält Bereich, Zuständigkeit, Datum, Status und Bezug zu älteren Entscheidungen fest, damit künftige Teams sie finden und prüfen können.

## Felder

Eine Architekturentscheidung soll auch nach dem ursprünglichen Meeting verständlich bleiben. Diese Struktur bewahrt Zuständigkeit, aktuellen Stand und Beziehungen zu anderen Entscheidungen.

| Feld | Typ | Was es erfasst |
| --- | --- | --- |
| Decision ID Pflichtfeld · Indexiert | Text | Feste Kennung zum Finden und Referenzieren einer Entscheidung. |
| Architecture domain Pflichtfeld · Indexiert | Einzelauswahl | Technischer Bereich der Entscheidung, etwa Daten oder Infrastruktur. **Optionen:** Application, Data, Integration, Infrastructure, Security |
| Status Pflichtfeld · Indexiert | Einzelauswahl | Aktuelle Phase des Arbeitsablaufs oder Lebenszyklus. **Optionen:** Proposed, Accepted, Superseded, Deprecated |
| Decision owner Pflichtfeld · Indexiert | Confluence-Benutzer | Für die Pflege der Entscheidung verantwortliche Person. |
| Decision date Pflichtfeld · Indexiert | Datum | Datum, an dem die Architekturentscheidung getroffen wurde. |
| Review date Indexiert | Datum | Geplanter Termin der nächsten Prüfung von Risiko, Dokument oder Entscheidung. |
| Supersedes Indexiert | Text | Kennung einer früheren Entscheidung, die diese ersetzt. |
| Related system Indexiert | Text | Von der Architekturentscheidung betroffenes System. |
