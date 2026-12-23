---
url: https://simpleasyty.com/de/simple-metadata/docs/forge-storage/
language: de
---

SPEICHERUNG & DATENSCHUTZ

# Speicherung in Forge

Welche Metadata-Daten Forge SQL und Forge KVS verwenden.

## Forge SQL

Aktuelle Schemata, aktuelle Metadaten für jede Seite und jedes Schema sowie ausgewählte Indexwerte für Berichtsfilter liegen in Forge SQL. Auch Hintergrundaufträge verwenden App-Speicher. Forge stellt den Speicher pro App-Installation in der Atlassian-Infrastruktur bereit.

## Forge KVS

Frühere Metadatenwerte werden als Snapshots in Forge KVS gespeichert. Schemarevisionen bleiben getrennt erhalten, damit ältere Metadaten mit ihrer Definition interpretiert werden können.

## Die App verwaltet den Speicherort

Metadata hat keine Speichern-als-Auswahl für einzelne Metadatensätze. Anders als bei statischen Simple-Tables-Tabellen können Editor:innen nicht zwischen Seiteninhalt, Anhang und Forge-Speicher wählen. Die Metadaten bleiben mit der Confluence-Seite und dem Schema verknüpft.
