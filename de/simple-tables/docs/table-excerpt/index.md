---
url: https://simpleasyty.com/de/simple-tables/docs/table-excerpt/
language: de
---

TABELLEN WIEDERVERWENDEN

# Table Excerpt und Table Excerpt Include

Table Excerpt und Table Excerpt Include sind Makros einer anderen Confluence-App. Mit ihnen lässt sich eine Tabelle an einer Stelle pflegen und auf weiteren Seiten anzeigen. Simple Tables kann die interaktive Tabelle in diesem Ablauf bereitstellen.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134152216)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Was die beiden Apps übernehmen

Die Makros erfüllen unterschiedliche Aufgaben. Richten Sie die Quelle zuerst ein und prüfen Sie die eingebundene Ansicht nach dem Veröffentlichen.

### Table Excerpt / Include

Verwaltet und platziert wiederverwendbare Inhalte. Die Quellseite bleibt der Ort, an dem Sie den Auszug bearbeiten.

### Simple Table

Zeigt Daten als interaktive Tabelle mit Suche, Sortierung, Filtern und weiteren Tabellenfunktionen an.

### Keine Excerpt-Datenquelle

Im Simple-Table-Editor gibt es keine eigene Quelle „Table Excerpt“. Das Include allein importiert keine Zeilen in eine andere Simple Table.

## Eine Simple Table wiederverwenden

Wenn Ihre Table-Excerpt-App Makros im Auszug unterstützt, können Sie eine Standard-Simple-Table als wiederverwendbaren Inhalt einbinden.

- 1

### Quelltabelle erstellen

Erstellen Sie auf der Quellseite eine Standard-Simple-Table und wählen Sie ihre Datenquelle. Veröffentlichen Sie die Seite und prüfen Sie die Tabelle.

- 2

### Auszug anlegen

Legen Sie mit Table Excerpt einen benannten Auszug um die Simple Table an, sofern Ihr Confluence-Editor diese Makrokombination zulässt.

- 3

### Auf der Zielseite einbinden

Fügen Sie Table Excerpt Include ein, wählen Sie den Namen und die Quelle des Auszugs und veröffentlichen Sie die Zielseite.

- 4

### Ergebnis prüfen

Öffnen Sie die veröffentlichte Zielseite und prüfen Sie, ob die Tabelle und ihre interaktiven Funktionen korrekt angezeigt werden.

Hinweis

Die Verschachtelung von Makros hängt vom Confluence-Editor und der Table-Excerpt-App ab. Die Vorschau im Seiteneditor muss nicht der veröffentlichten Ansicht entsprechen.

## Welches Simple-Tables-Makro passt?

Wählen Sie das Makro danach aus, wo die Tabelle erstellt und bearbeitet wird.

### Simple Table

Für Daten aus Dateien, eingefügten Inhalten oder Integrationen. Dies ist das Makro für den beschriebenen Wiederverwendungsablauf.

### Simple Table with Body

Für eine native Confluence-Tabelle, die direkt im Makroinhalt bearbeitet wird. Dieser Aufbau eignet sich nicht für eine verschachtelte Table-Excerpt-Include-Tabelle.

## Beispiel: dieselbe Übersicht auf mehreren Seiten

Ein Team möchte seine Lieferantenübersicht auf einer Teamseite und einer Beschaffungsseite zeigen.

Quellseite

Die Standard-Simple-Table zeigt Lieferant, Region und Status. Das Team pflegt ihre Datenquelle auf dieser Seite.

Table Excerpt

Ein benannter Auszug enthält die Tabelle, sofern die Makrokombination im Editor funktioniert.

Zielseiten

Table Excerpt Include zeigt den Auszug. Nach Änderungen an der Quelle prüfen Sie die veröffentlichte Ansicht erneut.

## Anleitung zur Excerpt-App

Die Einrichtung von Table Excerpt und Table Excerpt Include beschreibt der Anbieter der App.

- [**Table Excerpt und Table Excerpt Include** Offizielle Anleitung des App-Anbieters zu Auszügen, Namen und Include-Quellen.](https://docs.stiltsoft.com/tfac/cloud/table-excerpt-and-table-excerpt-include-42241623.html)

TABELLEN WIEDERVERWENDEN

## Andere Wege, Daten wiederzuverwenden

Wenn Sie Daten aus mehreren Confluence-Seiten als Live-Tabelle brauchen, verwenden Sie die passende Simple-Tables-Integration.

[**Confluence Content**](https://simpleasyty.com/de/simple-tables/docs/confluence-content/)[**Page Properties**](https://simpleasyty.com/de/simple-tables/docs/page-properties/)[**Native Confluence-Tabellen**](https://simpleasyty.com/de/simple-tables/docs/confluence-tables/)
