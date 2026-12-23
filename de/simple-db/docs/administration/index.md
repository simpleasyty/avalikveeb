---
url: https://simpleasyty.com/de/simple-db/docs/administration/
language: de
---

ADMINISTRATION & FEHLERBEHEBUNG

# App-Zugriff und Datenbankobjekte administrieren

Site-Administration, App-Zugriff und objektbezogene Rechte Read, Write und Admin unterscheiden.

## Zugang zur App steuern

Administration auf der App-Seite steuert, wer Simple DB öffnen darf. Zugelassene Personen und Gruppen der Site prüfen. Installation und Verwaltung der Confluence-App sind Aufgaben der Site-Administration. App-Zugang erteilt nicht automatisch Zugriff auf jedes Datenbankobjekt.

## Passende Rechte erteilen

Properties → Restrictions des Objekts öffnen. Read erlaubt Einsicht. Write umfasst Lesen und zulässige Datenänderungen sowie Beschreibungen und wiederverwendbare Ergebnisansichten. Admin verwaltet zusätzlich Objektbeschränkungen und das Schema physischer Tabellen. Anzeigeeinstellungen verleihen keinen SQL-Schreibzugriff. Für Einbettungen gelten weiterhin die Seitenrechte.

## Gemeinsame Ansichten und Prozesse betreiben

Mit dem erforderlichen Write unter Properties → Result views Darstellungen ordnen und die Standardansicht wählen. Processes zeigt wartende, aktive, abgeschlossene, fehlgeschlagene und abgebrochene Arbeit, Fehler sowie Fortsetzen und Entfernen. Vor einem erneuten Versuch bereits gespeicherte Änderungen prüfen.

## Verfügbarkeit prüfen

SQL Builder, SQL View/AST-Tabs, Ask Rovo und Integrationsübersichten hängen von Installation oder Plattform ab. Table, Chart, Cards und Metrics sind für geeignete Leseergebnisse verfügbar. Objekt-Admin ist keine Anleitung, interne Entwicklerwerkzeuge einzuschalten. Fehlende Bedienelemente anhand der tatsächlichen Konfiguration erklären, statt allen Nutzern jede Option zu versprechen.
