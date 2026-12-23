---
url: https://simpleasyty.com/de/simple-db/docs/column-display/
language: de
---

SEITENMAKROS & ANSICHTEN

# Spaltenanzeige und Feldformate konfigurieren

Text, Zahlen, Datum, boolesche Werte, Status und Atlassian-Verweise darstellen, ohne SQL-Typen zu ändern.

## Anzeige und Schema sind getrennt

Die Einstellungen einer Ergebnisansicht öffnen und Columns wählen. Felder ordnen, Header setzen, das schreibgeschützte Data field prüfen und Sichtbarkeit ändern. Die Vorschau der ersten Zeile kontrollieren. Diese Einstellungen gehören zur Darstellung; physische SQL-Spalten werden unter Properties → Columns verwaltet.

## Text, Zahlen und Datum

Text unterstützt ein- oder mehrzeilige Anzeige und Links im gleichen oder neuen Tab. Zahlen bieten Plain, Decimal, Compact, Percent und Currency, Genauigkeit und einen optionalen Fortschrittsbalken. Datum unterstützt Date oder Date & time sowie lokale, ISO8601- oder benutzerdefinierte Formate. Der gespeicherte SQL-Wert bleibt unverändert.

## Boolesche Werte und Enum/Status

Boolesche Felder stellen unterstützte Wahr/Falsch-Werte dar. Enum-Werte bieten Pill, Status, Colored text, Simple und Raw mit Farben je Wert. Bei einer physischen SQL-ENUM sind die erlaubten Optionen schemafest: Farben in der Ansicht ändern, die erlaubte Wertemenge hingegen über die SQL-Definition.

## Atlassian-Verweise und Zugriff

Der Confluence-Katalog kann Nutzer-, Seiten- und Space-Verweise auflösen, wenn der passende Resolver verfügbar ist. Werte im erwarteten Format speichern und mit einem vorgesehenen Leser testen. Die Darstellung eines Verweises gewährt keinen Inhaltszugriff. Ein verstecktes Feld ist keine Zugriffsrichtlinie.

## Enum-Werte erkennen und Farben auswählen

Beim Wechsel einer Spalte zu Enum werden unterschiedliche Werte aus der geladenen Vorschau erkannt, bis zu 25 Werte. Bei vorhandenen Konfigurationen ergänzt Use loaded values fehlende Optionen und erhält eigene Farben und Beschreibungen. Die Farbauswahl bietet dieselben 36 Farben wie Simple Tables. Dabei werden weder ungeladene Datenbankzeilen durchsucht noch SQL-ENUM-Definitionen geändert.
