---
url: https://simpleasyty.com/de/simple-metadata/docs/field-group/
language: de
---

FELDTYPEN

# Feldgruppen

Benannte Unterfelder in einem verschachtelten Objekt ordnen.

## Wann verwenden?

Verwenden Sie Feldgruppe, wenn Werte zusammengehören, etwa eine Adresse oder Zuständigkeitsdetails.

## Feld konfigurieren

Fügen Sie der Gruppe verschachtelte Eigenschaften hinzu. Jedes Kindfeld hat eigenen Typ, Bezeichnung, Pflichtfeldstatus und passende Einschränkungen. Gruppen können weitere Gruppen oder Listen enthalten.

## Beispiel

So kann dieses Feld in einem Schema verwendet werden.

- **Prüfer:in** Wer den Datensatz geprüft hat

Person

- **Prüfdatum** Wann die Prüfung stattfand

Nur Datum

- **Entscheidung** Das Ergebnis der Prüfung

Einzelauswahl

Diese drei Unterfelder gehören zur Gruppe Prüfdetails.

## Wichtiges Verhalten

Die Gruppe selbst ist kein Berichtsfilter. Indexieren Sie geeignete skalare Kindfelder und halten Sie ihre Pfade bei Änderungen an einem aktiven Schema stabil.
