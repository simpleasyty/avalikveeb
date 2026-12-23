---
url: https://simpleasyty.com/de/simple-metadata/docs/template-business-continuity-register/
language: de
---

SCHEMAVORLAGEN

# Register für Geschäftskontinuität

Dokumentieren Sie Wiederherstellungsziele kritischer Dienste und machen Sie Planung und Tests nachvollziehbar.

Kontinuitätsplanung beginnt mit der Frage, welche Dienste wichtig sind und welche Ausfallzeit oder welcher Datenverlust tragbar ist. Diese Vorlage hält Ziele, Wiederherstellungszuständigkeit, Pläne und Testtermine fest, damit Erwartungen und Übungen vergleichbar werden.

## Felder

Wiederherstellungsziele müssen konkret genug sein, um sie zu testen. Diese Struktur verbindet geschäftliche Erwartungen mit einem verantworteten Plan und regelmäßigen Übungen.

| Feld | Typ | Was es erfasst |
| --- | --- | --- |
| Business service Pflichtfeld · Indexiert | Text | Kritischer Dienst, für den Kontinuität und Wiederherstellung geplant werden. |
| Service owner Pflichtfeld · Indexiert | Confluence-Benutzer | Für den Geschäftsdienst verantwortliche Person. |
| Criticality Pflichtfeld · Indexiert | Einzelauswahl | Bedeutung des Anbieters oder Dienstes für den Betrieb. **Optionen:** Low, Medium, High, Critical |
| Maximum tolerable downtime Indexiert | Zahl | Längste tolerierbare Unterbrechung; Einheit im eigenen Prozess festlegen. |
| RTO Pflichtfeld · Indexiert | Zahl | Recovery Time Objective: Zielzeit bis zur Wiederherstellung; Einheit festlegen. |
| RPO Pflichtfeld · Indexiert | Zahl | Recovery Point Objective: maximal akzeptiertes Datenverlustfenster; Einheit festlegen. |
| Recovery owner Pflichtfeld · Indexiert | Confluence-Benutzer | Für die Wiederherstellung verantwortliche Person. |
| Recovery plan | Text | Verweis auf oder Beschreibung der Schritte zur Wiederherstellung. |
| Last test date Indexiert | Datum | Datum des letzten Tests des Wiederherstellungsplans. |
| Next test date Indexiert | Datum | Geplanter Termin des nächsten Wiederherstellungstests. |
