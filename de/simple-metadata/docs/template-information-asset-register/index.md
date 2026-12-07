---
url: https://simpleasyty.com/de/simple-metadata/docs/template-information-asset-register/
language: de
---

SCHEMAVORLAGEN

# Register für Informationswerte

Erfassen Sie wichtige Informationswerte mit Eigentümerschaft, Schutzbedarf und Prüfbedarf.

Eine Organisation kann Informationen nur prüfen, wenn sie sie kennt. Diese Vorlage inventarisiert Datensätze, Dokumente, Systeme und Dienste mit Zuständigkeit, Schutzbedarf, Speicherort und Prüftermin als Grundlage für Sicherheits- und Datenschutzprüfungen.

## Felder

Ein Inventar hilft nur, wenn sich ein Wert identifizieren, sein Schutzbedarf verstehen und sein Speicher- oder Prüfort finden lässt. Diese Struktur verbindet diese Fragen.

| Feld | Typ | Was es erfasst |
| --- | --- | --- |
| Asset name Pflichtfeld · Indexiert | Text | Eindeutiger Name des erfassten Informationswerts. |
| Asset owner Pflichtfeld · Indexiert | Confluence-Benutzer | Person mit Verantwortung für Informationswert und Prüfung. |
| Asset type Pflichtfeld · Indexiert | Einzelauswahl | Art des Werts, zum Beispiel Datensatz, Dienst oder Dokument. **Optionen:** Information, System, Service, Dataset, Document |
| Business criticality Indexiert | Einzelauswahl | Bedeutung von Anwendung oder Informationswert für den Betrieb. **Optionen:** Low, Medium, High, Critical |
| Classification Pflichtfeld · Indexiert | Einzelauswahl | Schutzstufe für angemessene Behandlung und Weitergabe der Inhalte. **Optionen:** Public, Internal, Confidential, Restricted |
| Contains personal data Indexiert | Ja / Nein | Kennzeichnet, ob der Wert personenbezogene Daten enthält. |
| Storage location Indexiert | Text | Speicher- oder Hostingort des Informationswerts. |
| Retention Indexiert | Einzelauswahl | Gewählte Aufbewahrungsfrist des Informationswerts; keine automatische Löschung. **Optionen:** 1 year, 3 years, 5 years, 7 years, Indefinite |
| Last review Indexiert | Datum | Datum der letzten Prüfung des Datensatzes. |
