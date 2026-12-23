---
url: https://simpleasyty.com/de/guides/build-project-portfolio-with-metadata/
language: de
---

Simple Metadata

# Ein Projektportfolio aus Confluence-Seitenmetadaten erstellen

Ein Portfolio funktioniert am besten, wenn jedes Projektteam seine eigene Seite pflegt und alle Seiten dieselben Fragen beantworten. Mit Simple Metadata legen Sie Felder einmal fest, erfassen Werte neben den Projektinhalten und erstellen einen Bericht, ohne diese Werte in eine zentrale Tabelle zu kopieren.

Einsteigen  30 Min. zum Ausprobieren

## Ihr Ergebnis

Drei Projektseiten liefern einen Bericht. Die Auswahl Open zeigt Alpha und Gamma; die Metadaten werden weiterhin auf der jeweiligen Projektseite gepflegt.

## Bevor Sie beginnen

- Simple Metadata ist installiert; Sie haben Zugriff auf die Global Page und dürfen ein Schema erstellen.

- Drei bearbeitbare Confluence-Seiten und ein Leserkonto zum Prüfen des veröffentlichten Berichts.

## Praxisbeispiel

Werte für drei Projektseiten

```
Page    status   team       budget
Alpha   Open     Platform   1200
Beta    Done     Platform    800
Gamma   Open     Support     400
```

1

## Datensatz und Felder festlegen

Eine Projektseite entspricht einem Projektdatensatz. Verwenden Sie den Seitentitel als Namen. Definieren Sie status als Auswahl mit Open und Done, team als Text oder Auswahl und budget als Zahl. Verwenden Sie gemeinsame Bedeutungen statt eines eigenen Schemas für jedes Projekt.

2

## Das Projektschema erstellen

Öffnen Sie Apps → Simple Metadata → Schemas und erstellen Sie ein Schema von Grund auf. Fügen Sie die drei Felder hinzu, machen Sie status zum Pflichtfeld und indexieren Sie benötigte Filterfelder wie status und team. Prüfen Sie Seiten- und Benutzerbeschränkungen vor dem Erstellen.

3

## Werte direkt beim Projekt erfassen

Bearbeiten Sie Alpha, fügen Sie das Makro Simple Metadata ein und wählen Sie das Projektschema. Speichern Sie das Makro, veröffentlichen Sie die Seite und tragen Sie die Beispielwerte im Erfassungsformular ein. Wiederholen Sie dies auf Beta und Gamma mit demselben Schema. Ein zweites Makro derselben Seite und desselben Schemas erzeugt keinen zweiten Projektdatensatz.

4

## Eine Berichtsseite erstellen

Fügen Sie auf einer separaten Seite Simple Metadata Report ein. Wählen Sie das Projektschema und ergänzen Sie Projektfelder und Seitentitel. Machen Sie status als Leserfilter verfügbar. Feste Filter begrenzen den Bericht unabhängig von Leserentscheidungen; für dieses vollständige Beispiel bleiben sie leer.

5

## Veröffentlichen und Zielgruppe prüfen

Speichern und veröffentlichen Sie das Makro und testen Sie Open. Entfernen Sie den Leserfilter für die vollständige berechtigte Auswahl. Nutzen Sie Load more, falls weitere Ergebnisse verfügbar sind, bevor Sie sichtbare Zeilen als Gesamtportfolio betrachten. Ein Bericht gewährt keinen Zugriff auf geschützte Projektseiten.

6

## Schema und Datensätze getrennt pflegen

Ändern Sie Projektwerte über das Erfassungsformular. Ändern Sie das gemeinsame Schema nur bei einer neuen Datendefinition und prüfen Sie die Abstimmung bestehender Datensätze. Der Metadatenstatus ist ein eigenes Feld; Confluence-Seitenstatus und Seitenverantwortlicher sind separater Systemkontext.

## Ergebnis überprüfen

- Ohne Filter erscheinen Alpha, Beta und Gamma; Open liefert Alpha und Gamma.

- Ändern Sie Alphas Budget über die Erfassung und prüfen Sie den neuen Wert nach dem Aktualisieren des Berichts.

- Ein Leser darf durch den Bericht keinen zusätzlichen Zugriff auf eine Quellseite erhalten.

## Wenn etwas nicht wie erwartet aussieht

### Das Schema fehlt in der Erfassung

Prüfen Sie Bereichs-, Label- und Gruppenbeschränkungen des Schemas sowie die Bearbeitungsrechte auf der Seite.

### Status lässt sich nicht als Leserfilter anbieten

Indexieren Sie status und schließen Sie erforderliche Schemaabstimmung oder Indexwartung ab, bevor Sie erneut testen.

## In der Dokumentation weiterlesen

- [Schema erstellen](https://simpleasyty.com/de/simple-metadata/docs/create-schema-scratch/)

- [Auf Seiten erfassen](https://simpleasyty.com/de/simple-metadata/docs/capture-macro/)

- [Feste und verfügbare Filter](https://simpleasyty.com/de/simple-metadata/docs/report-filters/)

- [Schemaberechtigungen](https://simpleasyty.com/de/simple-metadata/docs/permissions/)

## Fragen zu diesem Workflow

**Gewährt eine Berichtskopie jemandem Zugriff?** 

Nein. Ein normaler Bericht prüft Quellseiten- und Schemaberechtigungen. Gewähren Sie erforderlichen Zugriff über die üblichen Berechtigungswege.
