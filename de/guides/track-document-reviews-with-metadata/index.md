---
url: https://simpleasyty.com/de/guides/track-document-reviews-with-metadata/
language: de
---

Simple Metadata

# Ein Dokumentprüfregister in Confluence erstellen

Ein Prüfregister zeigt, welches Dokument Aufmerksamkeit braucht, und verlinkt auf die Quelle. Verwenden Sie ausdrückliche Prüffelder, statt das letzte Änderungsdatum einer Seite als Nachweis einer inhaltlichen Prüfung zu behandeln.

Workflow aufbauen  25 Min. zum Ausprobieren

## Ihr Ergebnis

Ein Register mit festem Datumsstichtag und Statusfiltern, dessen Datensätze auf die Dokumentseiten verweisen.

## Bevor Sie beginnen

- Simple Metadata, Schemaverwaltung und Bearbeitungsrechte auf drei Testdokumenten.

- Eine vereinbarte Bedeutung von Draft, Review und Approved sowie ein fester Prüf-Stichtag.

## Praxisbeispiel

Drei Dokumente; Stichtag ist 2027-01-31

```
Page             status     reviewer   review_date
Security policy  Approved   Maya       2027-01-15
Access policy    Review     Noah       2027-01-10
Backup policy    Draft      Maya       2027-03-01
```

1

## Die Prüfregeln festlegen

Vereinbaren Sie, wer Prüfungen erfasst, was Approved bedeutet und ob review_date die nächste Prüfung bezeichnet. Dieses Beispiel verwendet den nächsten Prüftermin. Ein Metadatenstatus bildet allein weder Freigaben noch Erinnerungen noch Confluence-Berechtigungen ab.

2

## Das Registerschema erstellen

Definieren Sie status als verpflichtende Auswahl, reviewer als Confluence-Benutzerreferenz und review_date als Datum. Indexieren Sie Status und Datum sowie bei Bedarf den Prüfer. Beschreiben Sie die Datumsbedeutung und prüfen Sie Bereichs- und Benutzerbeschränkungen.

3

## Jedes Dokument erfassen

Fügen Sie das Makro Simple Metadata auf den drei Testseiten ein und wählen Sie dasselbe Schema. Erfassen Sie die Beispielwerte und ersetzen Sie Maya und Noah durch echte Testbenutzer. Veröffentlichen Sie Seitenänderungen und prüfen Sie die gespeicherten Werte erneut.

4

## Die Prüfliste aufbauen

Fügen Sie Simple Metadata Report mit Seitentitel, status, reviewer und review_date ein. Setzen Sie einen festen Datumsfilter bis einschließlich 2027-01-31. Stellen Sie status als Leserfilter bereit, damit Leser die datumsbegrenzte Liste eingrenzen können.

5

## Prozesswerte und Seitenkontext vergleichen

Der Stichtag liefert Security policy und Access policy. Review reduziert die Liste auf Access policy. Seitenverantwortlicher und letzte Änderung sind optionale Systemspalten; sie ersetzen weder den Prüfer noch das nächste Prüfdatum.

6

## Die nächste Prüfung und Historie pflegen

Erfassen Sie nach der tatsächlichen Prüfung Status und nächsten Termin bewusst neu. Aktualisieren Sie den Bericht und prüfen Sie, dass das Dokument den alten Stichtag verlässt. Die Metadatenhistorie zeigt gespeicherte Metadatenänderungen; Seiteninhaltsversionen sind eine separate Historie.

## Ergebnis überprüfen

- Der Stichtag liefert zwei Dokumente, Review nur Access policy.

- Setzen Sie dessen review_date auf 2027-03-01: Es verschwindet aus der Stichtagsliste.

- Der Prüfer kann die verlinkte Seite und die berechtigten Historiensichten öffnen.

## Wenn etwas nicht wie erwartet aussieht

### Ein geprüftes Dokument bleibt sichtbar

Prüfen Sie gespeicherten nächsten Termin und festen Berichts-Stichtag und aktualisieren Sie. Ein geänderter Confluence-Seitenstatus ändert den Metadatenstatus nicht.

### Es kommen keine Erinnerungen

Dieser Ablauf erstellt eine Prüfliste. Vereinbaren Sie eine Prüfroutine oder einen separat konfigurierten Benachrichtigungsprozess.

## In der Dokumentation weiterlesen

- [Confluence-Referenzen](https://simpleasyty.com/de/simple-metadata/docs/field-confluence-reference/)

- [Berichtsfilter](https://simpleasyty.com/de/simple-metadata/docs/report-filters/)

- [Metadatenhistorie](https://simpleasyty.com/de/simple-metadata/docs/entries-and-history/)

- [Systemfelder im Bericht](https://simpleasyty.com/de/simple-metadata/docs/report-macro/)

## Fragen zu diesem Workflow

**Schließt eine Seitenänderung die Prüfung ab?** 

Nein. Letzte Änderung ist Seitenkontext. Status und nächster Prüftermin werden in diesem Ablauf ausdrücklich in Metadaten erfasst.
