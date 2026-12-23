---
url: https://simpleasyty.com/de/simple-tables/docs/data-residency/
language: de
---

SPEICHERUNG & DATENSCHUTZ

# Datenresidenz

Simple Tables hält zentrale Tabelleninhalte in den Atlassian-gehosteten Diensten Confluence und Forge. Dafür wird keine von Simpleasyty betriebene externe Datenbank verwendet.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Demo-Anleitung ansehen](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133758999)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Wo Tabellendaten liegen

Der Speicherort hängt davon ab, woher die Daten stammen und welche Option beim Speichern gewählt wurde. Diese Übersicht zeigt die vier Möglichkeiten.

Auf der Confluence-Seite

Für eingefügte oder importierte Daten, die inline gespeichert werden, liegen Tabellendaten und Einstellungen beim Makro auf dieser Seite.

In der nativen Tabelle

Bei Simple Table with Body bleibt die Confluence-Tabelle auf der Seite die Quelle, mit der Editoren arbeiten.

Als Seitenanhang

Für größere Datensätze oder wenn Sie dies wählen, speichert Simple Tables die Tabellendaten als Anhang auf derselben Confluence-Seite.

Atlassian Store (Forge)

Statische Zeilen werden im Forge-Speicher gespeichert; das Makro behält eine Referenz darauf.

## Was Datenresidenz hier bedeutet

Confluence-Seiteninhalte und Anhänge folgen den Datenresidenzeinstellungen Ihrer Site. Atlassian Store verwendet Forge-Speicher, der die Datenresidenz der Host-Site unterstützt. Simple Tables bietet keine unabhängige Regionsauswahl.

## Was passiert beim Löschen einer Seite?

Seiteninhalte, native Tabellen und Anhänge folgen dem Seitenlebenszyklus und den Wiederherstellungsregeln von Confluence. Atlassian-Store-Daten werden separat gespeichert: Das Löschen einer Seite bestätigt nicht, dass auch ihre Forge-Daten gelöscht wurden. Ein Speicherwechsel lässt frühere Seitenversionen, Anhänge und exportierte Kopien unverändert.

- [**Speicheroptionen und Aufbewahrung vergleichen** Vergleichen Sie Seiteninhalt, Anhänge und Atlassian Store sowie deren Aufbewahrung.](https://simpleasyty.com/de/simple-tables/docs/forge-storage/)

## Externe Quellen

Bei einer URL-basierten Datenquelle gelten für das Quellsystem eigene Richtlinien zu Datenstandort und Aufbewahrung.

ZUSÄTZLICHE NACHWEISE

## Für eine Sicherheits- oder Lieferantenprüfung

Lesen Sie die veröffentlichten Details zu Datenabfluss, Runs on Atlassian und Plattformarchitektur.

[**Kein Datenabfluss** Prüfen Sie die deklarierten externen Datenflüsse der App.](https://simpleasyty.com/de/simple-tables/docs/data-egress/)[**Läuft auf Atlassian** Sehen Sie, was der Status für Hosting und Datenverarbeitung bedeutet.](https://simpleasyty.com/de/simple-tables/docs/runs-on-atlassian/)[**Plattformarchitektur** Verstehen Sie die Plattformgrenze und den Datenpfad.](https://simpleasyty.com/de/trust-center/platform/architecture/)
