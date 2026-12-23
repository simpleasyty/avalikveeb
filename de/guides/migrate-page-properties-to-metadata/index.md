---
url: https://simpleasyty.com/de/guides/migrate-page-properties-to-metadata/
language: de
---

Simple Metadata

# Page Properties in strukturierte Metadaten übernehmen

Page Properties enthalten oft leicht unterschiedliche Bezeichnungen und Werte, die im Bericht gleich aussehen. Beginnen Sie mit einem Bericht und bekannten Seiten. Simple Metadata kann daraus Schemadatensätze importieren und den ursprünglichen Confluence-Inhalt zum Vergleich erhalten.

Vertiefen  30 Min. zum Ausprobieren

## Ihr Ergebnis

Ein geprüftes Schema, importierte Datensätze für einen Pilotbericht und ein kontrollierter Wechsel zum Metadata Report.

## Bevor Sie beginnen

- Zugriff auf Simple-Metadata-Verwaltung und Leserechte auf Quellseiten.

- Ein Page Properties Report oder ein bekannter Bereich mit Label. Das Platzieren von Erfassungsmakros benötigt zusätzlich Seitenbearbeitungsrechte.

## Praxisbeispiel

Eine überschaubare Importkampagne

```
Source report: Project portfolio
Spaces: PROJECTS
Label: project-record
Properties: Status, Team, Budget
Pilot pages: Alpha, Beta, Gamma
```

1

## Den Pilotbericht erfassen

Notieren Sie Bereiche, Labels, ausgewählten Page-Properties-Block und einige repräsentative Seiten. Vergleichen Sie dort Status, Team und Budget. Beachten Sie Leerwerte, doppelte Eigenschaftsnamen und numerisch aussehende Kennungen: Die Erkennung kennt deren fachliche Bedeutung nicht.

2

## Den Import öffnen

Wählen Sie unter Schemas Import und anschließend Page Properties. Suchen Sie den Quellbericht und prüfen Sie seinen Umfang. Ohne passenden Bericht verwenden Sie Bereich und Label. Halten Sie den Pilot so klein, dass Sie jede eingeschlossene Seite erklären können.

3

## Das abgeleitete Schema prüfen

Prüfen Sie Stichprobenseiten und Feldzuordnung. Budget wird nur bei echten Mengen zur Zahl; vereinheitlichen Sie Statuswerte und indexieren Sie Filterfelder. Die Vorschau ist eine Stichprobe zur Schemaerkennung. Der Import verarbeitet die passende Kampagne, nicht nur sichtbare Vorschauzeilen.

4

## Erfassungsmakros bewusst platzieren

Entscheiden Sie in der Bestätigung, ob Erfassungsmakros auf importierten Seiten erscheinen sollen. Dafür ist neben Lesen auch Aktualisieren nötig. Jede Kampagne erzeugt ein eigenes Schema. Überlappende Berichte werden nicht automatisch in einem einzigen Schema dedupliziert.

5

## Den Hintergrundauftrag verfolgen

Starten Sie den Import und prüfen Sie Processes. Untersuchen Sie übersprungene Seiten und Fehler, statt Suchtreffer mit importierten Datensätzen gleichzusetzen. Eine Makroplatzierung kann fehlschlagen, obwohl die Metadaten schon importiert wurden. Prüfen Sie die Phase vor einem vollständigen Neuimport.

6

## Vor dem Berichtswechsel vergleichen

Erstellen Sie einen Simple Metadata Report mit dem importierten Schema. Vergleichen Sie Seitennamen und Werte mit dem Original, testen Sie eine Erfassungsänderung und einen Filter. Page Properties bleiben bestehen. Vereinbaren Sie den künftigen Bearbeitungsort und wechseln Sie erst nach erfolgreicher Prüfung.

## Ergebnis überprüfen

- Der Quellumfang der Kampagne entspricht dem gewählten Bericht.

- Jede Pilotseite besitzt die erwarteten Status-, Team- und Budgetwerte.

- Bei einer nur lesbaren Quelle wird die Erfassungsmakro-Platzierung separat geprüft.

## Wenn etwas nicht wie erwartet aussieht

### Vorschau- und Importanzahl unterscheiden sich

Die Vorschau ist eine Stichprobe. Prüfen Sie Kampagnenumfang, Berechtigungen, übersprungene Datensätze und Auftragsdiagnosen.

### Metadaten sind vorhanden, aber das Erfassungsmakro fehlt

Prüfen Sie die gewählte Platzierung, Bearbeitungsrechte des Initiators und Platzierungsfehler unter Processes.

## In der Dokumentation weiterlesen

- [Page-Properties-Import](https://simpleasyty.com/de/simple-metadata/docs/page-properties/)

- [Erkannte Typen prüfen](https://simpleasyty.com/de/simple-metadata/docs/field-types/)

- [Ersatzbericht erstellen](https://simpleasyty.com/de/simple-metadata/docs/report-macro/)

- [Berechtigungen](https://simpleasyty.com/de/simple-metadata/docs/permissions/)

## Fragen zu diesem Workflow

**Entfernt der Import die ursprünglichen Makros?** 

Nein. Page-Properties- und Berichtsmakros bleiben bestehen. Planen Sie den Bearbeitungs- und Berichtswechsel nach der Datenprüfung separat.
