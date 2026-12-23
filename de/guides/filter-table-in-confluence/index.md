---
url: https://simpleasyty.com/de/guides/filter-table-in-confluence/
language: de
---

Simple Tables

# Eine Tabelle in Confluence filtern

Native Tabellen konzentrieren sich auf Bearbeitung, Formatierung und Sortierung. Für interaktive Zeilenfilter benötigen Sie eine Funktion mit Filterunterstützung.

Workflow aufbauen  15 Min. zum Ausprobieren

## Ihr Ergebnis

Eine wiederverwendbare Ansicht offener Aufgaben und eine klare Trennung zwischen gespeicherten Vorgaben und lokalen Leserfiltern.

## Bevor Sie beginnen

- Simple Tables ist auf der Confluence-Site installiert; Sie dürfen die Beispielseite bearbeiten.

- Ein kleiner repräsentativer Datensatz. Behalten Sie die Überschriften Task, Team, Status, Hours und Due im gesamten Beispiel bei.

## Praxisbeispiel

Vier Aufgaben zum Nachvollziehen des Ergebnisses

```
Task,Team,Status,Hours,Due
Alpha,Platform,Open,8,2027-01-15
Beta,Platform,Done,5,2027-02-01
Gamma,Support,Open,3,2027-01-20
Delta,Support,Done,0,2027-02-05
```

1

## Quelle wählen und vier Datensätze prüfen

Fügen Sie das Beispiel in ein Simple Table-Makro ein oder umschließen Sie eine native Tabelle mit Simple Table with Body. Hours ist eine Zahl, Due ein Datum und Status ein Enum oder einheitlicher Text. Prüfen Sie zunächst vier Datensätze ohne Bedingungen.

2

## Suche und Filter aktivieren

Aktivieren Sie unter Display die Such-/Filterleiste. Search eignet sich für einen Texttreffer wie Alpha. Filter vergleicht eine bestimmte Spalte mit einem typisierten Wert. Gruppierung ordnet Ergebnisse, ersetzt aber keinen Filter.

3

## Eine nützliche Abfrage aufbauen

Fügen Sie in der Einstellungsvorschau Status ist Open hinzu. Für größere offene Aufgaben ergänzen Sie Hours größer als 5 und verknüpfen die Regeln mit AND. Dann bleibt nur Alpha. OR würde jede Zeile einschließen, die mindestens eine Bedingung erfüllt.

- 1Status ist Open liefert Alpha und Gamma.

- 2Status ist Open AND Hours > 5 liefert Alpha.

- 3Löschen Sie Bedingungen, bevor Sie die vollständige Anzahl prüfen.

4

## Die Startansicht speichern

Legen Sie Modus und Bedingungen in der Einstellungsvorschau fest, speichern Sie das Makro und veröffentlichen Sie die Seite. Leser können Suche und Filter lokal verändern, ohne diese Auswahl in die gemeinsame Konfiguration zurückzuschreiben.

5

## Den Ergebnisumfang prüfen

Die Steuerung arbeitet mit den aufgelösten Tabellendaten und verändert weder native Tabelle noch Originaldatei. Benötigen Sie weitere Quelldatensätze, ändern Sie die Quelle. Ausgeblendete Bedienelemente sind Darstellungseinstellungen und keine Zugriffsrechte.

## Ergebnis überprüfen

- Open liefert zwei Aufgaben; Open AND Hours > 5 liefert eine.

- Testen Sie eine unmögliche Bedingung und stellen Sie anschließend alle vier Datensätze wieder her.

- Prüfen Sie die Seite mit einem Leserkonto. Lokale Filter dürfen den Einstieg anderer Leser nicht verändern.

## Wenn etwas nicht wie erwartet aussieht

### Die Regel liefert keine Treffer

Prüfen Sie Datentyp, Schreibweise, AND/OR und andere aktive Regeln. Testen Sie die Bedingung zuerst einzeln.

### Der Leserfilter verschwindet nach erneutem Öffnen

Leseraktionen bleiben lokal. Speichern Sie die gemeinsame Startabfrage in der Einstellungsvorschau und veröffentlichen Sie das Makro.

## In der Dokumentation weiterlesen

- [Tabellensuche](https://simpleasyty.com/de/simple-tables/docs/search-bar/)

- [Gruppierung](https://simpleasyty.com/de/simple-tables/docs/grouping/)

- [Spaltendatentypen](https://simpleasyty.com/de/simple-tables/docs/data-type-column/)

## Fragen zu diesem Workflow

**Bieten native Tabellen Tabellenkalkulationsfilter in Überschriften?** 

Native Funktionen ändern sich. Die Atlassian-Anleitung behandelt derzeit Bearbeitung, Formatierung, Diagramme und Sortierung. Prüfen Sie den Editor Ihrer Site.

**Verändert Simple Tables die Quelldaten beim Filtern?** 

Nein. Die Suche verändert die sichtbaren Zeilen für den Leser, ohne die ursprüngliche Datei umzuschreiben.
