---
url: https://simpleasyty.com/de/simple-metadata/docs/template-security-risk-register/
language: de
---

SCHEMAVORLAGEN

# Register für Sicherheitsrisiken

Erfassen Sie Sicherheitsrisiken einheitlich, damit Teams Risiken vergleichen, Maßnahmen zuweisen und rechtzeitig erneut prüfen können.

Sicherheitsrisiken lassen sich besser bearbeiten, wenn Teams betroffenen Wert, Bedrohung, Bewertung und Zuständigkeit einheitlich beschreiben. Diese Vorlage bietet ein gemeinsames Register für offene Risiken und Maßnahmen; Bewertung und Entscheidungen bleiben bei Ihrem Team.

## Felder

Wenn ein neues Risiko auftaucht: Welche Angaben braucht Ihr Team, um sofortiges Handeln oder eine spätere Prüfung zu entscheiden? Diese Struktur verbindet eine gemeinsame Bewertung mit dem nächsten Schritt.

| Feld | Typ | Was es erfasst |
| --- | --- | --- |
| Risk ID Pflichtfeld · Indexiert | Text | Feste Kennung zur Verfolgung des Risikos. |
| Asset Pflichtfeld · Indexiert | Text | System, Information oder anderer vom Risiko betroffener Wert. |
| Threat Pflichtfeld | Text | Sicherheitsereignis, das den Wert beeinträchtigen könnte. |
| Likelihood Pflichtfeld · Indexiert | Einzelauswahl | Geschätzte Wahrscheinlichkeit des Eintritts der Bedrohung. **Optionen:** Low, Medium, High, Critical |
| Impact Pflichtfeld · Indexiert | Einzelauswahl | Schwere der Folgen, falls die Bedrohung eintritt. **Optionen:** Low, Medium, High, Critical |
| Risk score Indexiert | Zahl | Numerische Risikobewertung; keine automatische Berechnung enthalten. |
| Owner Pflichtfeld · Indexiert | Confluence-Benutzer | Für diesen Risiko-, Richtlinien- oder Dokumentdatensatz verantwortliche Person. |
| Treatment | Text | Geplante Reaktion oder Maßnahme gegen das Risiko. |
| Status Pflichtfeld · Indexiert | Einzelauswahl | Aktuelle Phase des Arbeitsablaufs oder Lebenszyklus. **Optionen:** Open, Accepted, Mitigating, Resolved |
| Review date Indexiert | Datum | Geplanter Termin der nächsten Prüfung von Risiko, Dokument oder Entscheidung. |
