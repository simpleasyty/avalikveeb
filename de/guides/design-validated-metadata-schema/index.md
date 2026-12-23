---
url: https://simpleasyty.com/de/guides/design-validated-metadata-schema/
language: de
---

Simple Metadata

# Ein Metadatenschema für konsistente Eingaben entwerfen

Verlässliche Berichte beginnen mit einheitlichen Eingaben. Dieser Workflow erstellt ein kleines Anfrageschema und prüft gültige sowie ungültige Beispiele, bevor andere Teams davon abhängen. Validierung, Indexierung und Berechtigungen lösen dabei unterschiedliche Aufgaben.

Workflow aufbauen  25 Min. zum Ausprobieren

## Ihr Ergebnis

Ein Anfrageformular verlangt Kennung und Status, weist negativen Aufwand zurück und bietet nur bewusst indexierte Felder als Berichtsfilter an.

## Bevor Sie beginnen

- Berechtigung zum Erstellen und Verwalten eines Simple-Metadata-Schemas.

- Eine bearbeitbare Testseite und die Fragen, die Ihr späterer Bericht beantworten soll.

## Praxisbeispiel

Ein gültiges Dokument für das Erfassungsformular

```
{
  "request_id": "REQ-001",
  "status": "Open",
  "effort": 8,
  "review_date": "2027-01-15"
}
```

1

## Einen Datensatz definieren

Eine Seite steht für eine Anfrage. Die Kennung bleibt Text, damit REQ-001 eine Kennung bleibt. Verwenden Sie Auswahl für status, Zahl für effort und Datum für review_date. Wiederholte Elemente gehören nur dann in eine Liste, wenn sie tatsächlich Teil desselben Datensatzes sind.

2

## Pflichtfelder und Grenzen festlegen

Erstellen Sie ein Schema von Grund auf. Machen Sie request_id und status verpflichtend, erlauben Sie Open, Review und Closed und setzen Sie den Mindestwert für effort auf null. review_date erhält ein Datumsformat. Kurze Feldbeschreibungen helfen Autoren beim Ausfüllen.

3

## Filterfelder indexieren

Indexieren Sie status und review_date für Statusauswahl und Datumsbereiche im Bericht. Ein indexiertes Feld ist weder automatisch verpflichtend noch privat. Große Freitextbeschreibungen benötigen ohne konkrete Abfrageanforderung keinen Index.

4

## Eine gültige Erfassung testen

Fügen Sie auf der Testseite das Makro Simple Metadata ein und wählen Sie das Schema. Geben Sie das Beispiel ein, speichern Sie und öffnen Sie das Formular erneut. Prüfen Sie Kennung, numerische Nullwerte und Datum. Eine Schemavorschau allein beweist noch nicht, dass die Erfassung korrekt gespeichert wird.

5

## Typische Fehleingaben ausprobieren

Leeren Sie status und versuchen Sie negativen Aufwand. Prüfen Sie die Validierung, stellen Sie gültige Werte wieder her und speichern Sie. Testen Sie ein leeres optionales review_date separat: Optional bedeutet nicht, dass jeder ausgefüllte Wert gültig ist. Prüfen Sie die gewählten Indexfelder im Bericht.

6

## Eine wartbare Definition ausrollen

Prüfen Sie Schemaberechtigungen für Seiten und Personen und verwenden Sie das Schema auf weiteren Anfrageseiten. Bei Änderungen prüfen Sie Auswirkungen auf vorhandene Metadaten und verfolgen die Abstimmung unter Processes. Bewahren Sie Feldidentitäten, wenn Sie Beschriftungen ändern; ersetzen Sie nicht beiläufig Felder bestehender Berichte.

## Ergebnis überprüfen

- Das Beispiel lässt sich ohne Verlust der Kennung oder des Datums speichern und öffnen.

- Fehlender Status und negativer Aufwand werden erkannt; null Stunden sind zulässig.

- Die indexierten Felder stehen als Filter bereit; unberechtigte Kontexte können das Schema nicht verwenden.

## Wenn etwas nicht wie erwartet aussieht

### Vorhandene Metadaten entsprechen dem geänderten Schema nicht

Prüfen Sie Änderungsfolgen und Abstimmungsstatus. Reparieren Sie betroffene Werte gezielt, bevor Sie einem gefilterten Bericht vertrauen.

### Ein scheinbar gültiges Datum wird abgelehnt

Prüfen Sie, ob das Feld Datum, Datum und Uhrzeit oder ein anderes Format erwartet. Verwenden Sie hier 2027-01-15 als Kalenderdatum.

## In der Dokumentation weiterlesen

- [Feldtypen](https://simpleasyty.com/de/simple-metadata/docs/field-types/)

- [Indexierung](https://simpleasyty.com/de/simple-metadata/docs/indexing-and-filters/)

- [Validieren und reparieren](https://simpleasyty.com/de/simple-metadata/docs/capture-entry/)

- [Schemaabstimmung](https://simpleasyty.com/de/simple-metadata/docs/reconciliation/)

## Fragen zu diesem Workflow

**Wird ein indexiertes Feld automatisch zum Pflichtfeld?** 

Nein. Indexierung ermöglicht unterstützte Berichtsfilter. Pflichtfelder, Validierung und Zugriffsrechte werden separat festgelegt.
