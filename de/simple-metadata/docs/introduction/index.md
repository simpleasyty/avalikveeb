---
url: https://simpleasyty.com/de/simple-metadata/docs/introduction/
language: de
---

ERSTE SCHRITTE

# Einführung

Machen Sie aus Confluence-Seiten strukturierte, validierte und berichtsfähige Daten.

In Aktion erleben

Öffentliche Momentaufnahme mit Simple Tables; die Live-Makros erfordern Anmeldung und Zugriff.

[Öffentliche Vorschau öffnen](https://simpleasyty-demo.atlassian.net/wiki/spaces/METADATADEMO/overview)

## Runs on Atlassian

Simple Metadata wird von Simpleasyty entwickelt und läuft auf Atlassian Forge. Die App trägt das Runs-on-Atlassian-Siegel: Atlassian hostet Rechenleistung und Speicher und prüft Anforderungen an Datenresidenz und externe Verbindungen. Die erfassten Metadaten werden nicht in einer separaten Simpleasyty-Datenbank gespeichert.

- [**Runs on Atlassian** Erfahren Sie, wie Simple Metadata Atlassian Forge für Rechenleistung und Speicher nutzt und was vor der Installation zu prüfen ist.](https://simpleasyty.com/de/simple-metadata/docs/runs-on-atlassian/)

## Warum strukturierte Metadaten wichtig sind

Angaben wie Verantwortliche, Status oder nächster Prüftermin sind auf Confluence-Seiten oft uneinheitlich. Ein Schema gibt allen Seiten dieselben Felder und Regeln. So können Teams Werte prüfen und seitenübergreifend in Berichten vergleichen.

## Woher die Daten kommen

Autor:innen erfassen Werte über das Simple-Metadata-Makro auf einer Seite. Sie können auch vorhandene Page Properties importieren oder Schemata aus einem JSON- oder YAML-Paket übernehmen. Ein Import aus Page Properties ist eine Kopie und keine laufende Synchronisierung.

## Wo die Daten gespeichert werden

Metadaten sind mit Confluence-Seiten verknüpft, ihre Werte liegen aber im Forge-Speicher der App und nicht im Seiteninhalt. Aktuelle Schemata, Metadaten und Berichtsindizes nutzen Forge SQL; Verlauf und Schemarevisionen nutzen Forge KVS. Für Metadaten gibt es keine eigene Speichern-als-Auswahl.

- [**Datenresidenz** Erfahren Sie, wie der Forge-Speicher dem Standort Ihrer Atlassian-Site folgt.](https://simpleasyty.com/de/simple-metadata/docs/data-residency/)

- [**Speicherung in Forge** Sehen Sie, welche Daten in Forge SQL und Forge KVS liegen.](https://simpleasyty.com/de/simple-metadata/docs/forge-storage/)
