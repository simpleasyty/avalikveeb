---
url: https://simpleasyty.com/de/simple-db/docs/data-residency/
language: de
---

SPEICHERUNG & DATENSCHUTZ

# Datenresidenz

Erfahren Sie, wo App-Daten gespeichert werden, was Administratoren prüfen können und welche Bereiche gesondert bewertet werden müssen.

## Ihre Datenbank bleibt auf Atlassian-Infrastruktur

Simple DB nutzt Forge SQL für relationale Daten und Forge KVS für ergänzende Datensätze. Eine separate, von Simpleasyty gehostete Datenbank ist nicht nötig. Jede Confluence- oder Jira-Installation hat ihre eigene Datenbank.

## Was die Standorteinstellung umfasst

Forge unterstützt Datenresidenz für dauerhaft gehosteten Speicher einschließlich SQL und KVS. Berechtigte Apps nutzen die Hosting-, Pinning- und Migrationsverfahren von Atlassian. Simple DB bietet keine Regionsauswahl für einzelne Tabellen.

- [Atlassian: Forge-Datenresidenz](https://developer.atlassian.com/platform/forge/data-residency/)

## Prüfliste für Administratoren

Prüfen Sie die konkrete Installation in Atlassian Administration, bevor Sie eine Entscheidung zur Datenresidenz dokumentieren.

- Prüfen Sie den Datenresidenzstandort der Confluence-Site.

- Prüfen Sie zusätzlich zum Host-Produkt den Status von Simple DB. PINNED bestätigt die Bindung der erfassten App-Daten an den gewählten Standort.

- Prüfen Sie vor einem Standortwechsel den App-Status und Atlassians aktuelle Migrationshinweise; kontrollieren Sie den Status danach erneut.

- Dokumentieren Sie Site, App, gewählten Standort und Prüfdatum. Wenden Sie sich bei unklarem App-Status an den Support.

## Speicherort und Ausführungsort

Datenresidenz betrifft die erfassten gespeicherten Daten. Atlassian weist darauf hin, dass Forge-Aufrufe für Zuverlässigkeit und andere Plattformanforderungen teilweise außerhalb des Host-Produktstandorts ausgeführt werden können. PINNED garantiert daher nicht, dass jeder Vorgang ausschließlich in einer Region ausgeführt wird.

- [Atlassian: Forge-Datenresidenz](https://developer.atlassian.com/platform/forge/data-residency/)

## Exporte und Analytik getrennt prüfen

Heruntergeladene CSV- und SQL-Dateien liegen auf Ihrem Gerät oder am gewählten Ziel außerhalb der Kontrollen für Forge-Speicher. Die App deklariert außerdem Amplitude-Analyseverbindungen getrennt von ihrer SQL-Datenbank. Prüfen Sie dafür die Datenschutzerklärung und die Vorgaben Ihrer Organisation.

- [Datenschutzerklärung](https://simpleasyty.com/de/trust-center/privacy/)

## Weiterlesen

- [**Speicherung in Forge** Erfahren Sie, was Simple DB in Forge SQL, Forge KVS und im Browser speichert und was ein Seitenmakro oder Export tatsächlich enthält.](https://simpleasyty.com/de/simple-db/docs/forge-storage/)

- [**Datenbankzuverlässigkeit und SQL-Grenzen** Erfahren Sie mehr über Atlassians Datenbankisolation, Sicherungen und die gemeinsamen Grenzen einer Installation.](https://simpleasyty.com/de/simple-db/docs/storage-and-limits/)

- [**SQL und Daten importieren und exportieren** Laden Sie kompatible SQL-Skripte in Studio und exportieren Sie SQL-Text oder Abfrageergebnisse.](https://simpleasyty.com/de/simple-db/docs/sql-import-export/)

- [**Hintergrundprozesse** Arbeiten Sie weiter, während längere SQL-Abläufe und Vorlagenaufträge im Hintergrund fortschreiten.](https://simpleasyty.com/de/simple-db/docs/processes/)

- [**Zugriff auf Datenbankobjekte verwalten** Steuern Sie, wer Tabellen, Views, Abfragen und Projekte lesen und ändern darf.](https://simpleasyty.com/de/simple-db/docs/access-control/)

[Offizielle Atlassian-Dokumentation](https://developer.atlassian.com/platform/forge/data-residency/)
