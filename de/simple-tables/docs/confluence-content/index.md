---
url: https://simpleasyty.com/de/simple-tables/docs/confluence-content/
language: de
---

DATEN HINZUFÜGEN

# Confluence-Inhalte

Erstellen Sie eine Live-Tabelle aus den Confluence-Inhalten, die Ihr Team bereits erstellt. Durchsuchen Sie Seiten, Blogposts, Anhänge und weitere unterstützte Inhalte und wählen Sie die Felder für eine nützliche Ansicht aus.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133496834)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Was die Tabelle anzeigen kann

Die Standardfelder enthalten Titel und Inhaltstyp. Zusätzlich können Sie Space, Version, Erstellungsdatum, Aktualisierungsdatum, Ersteller, letzte Bearbeitung und Status wählen. Anhangsspezifische Felder erscheinen, wenn die Abfrage Anhänge liefert.

## Suchmethode wählen

Für übliche Suchen genügt das Formular. Wenn Sie genauere Bedingungen brauchen, verwenden Sie CQL. Beide Methoden liefern Confluence-Inhalte, aus denen Sie Felder auswählen können.

### Einfache Filter

Wählen Sie Inhaltstyp, Space, Labels und Text im Formular. Der Space ist optional; ein gemeinsames Label kann Inhalte aus mehreren Spaces finden.

### CQL

Schreiben Sie eine Confluence Query Language-Abfrage, wenn Sie über das einfache Formular hinausgehende Bedingungen benötigen.

## Eine Confluence-Suche zur Tabelle machen

Suche, Spalten und Vorschau bleiben gemeinsam sichtbar. Wählen Sie zuerst die Inhalte und dann die Felder für die Leser aus.

- 1

### Confluence-Inhalte auswählen

Fügen Sie ein Simple Table-Makro ein, öffnen Sie Integrations und wählen Sie Confluence Content.

- 2

### Suche festlegen

Filtern Sie unter Basic nach Inhaltstyp, optionalem Space, Label und Text. Für genauere Abfragen wechseln Sie zu CQL. Wählen Sie ein Ergebnislimit und dann Inhalte suchen.

- 3

### Felder auswählen

Prüfen Sie die Ergebnisse in der Vorschau und wählen Sie Felder unter Spalten. Passen Sie bei Bedarf die Typen an; ausgewählte Felder stehen oben und lassen sich neu anordnen.

- 4

### Konfigurieren und veröffentlichen

Wählen Sie Tabelle konfigurieren. Ergänzen Sie Sortierung, Filter, Gruppierung oder Formatierung und veröffentlichen Sie die Seite. Mit Aktualisieren laden Sie aktuelle Treffer sofort neu.

Tipp

**Diese Quelle durchsucht Confluence und erstellt eine Tabelle aus den gefundenen Inhalten** . Für eine Tabelle, die bereits auf einer Seite vorhanden ist, verwenden Sie stattdessen Simple Table with Body und Native Confluence-Tabellen.

## Beispiel: ein Live-Projektregister

Projektseiten in verschiedenen Spaces tragen das Label „project“. Die Tabelle sucht nach diesem Label, ohne die Suche auf einen Space zu begrenzen.

Projektseite Atlas

Space: Product · Letzte Aktualisierung: 12. Aug. 2026 · Bearbeitet von: Maya

Projektseite Beacon

Space: Operations · Letzte Aktualisierung: 14. Aug. 2026 · Bearbeitet von: Sam

Projektregister

Eine Zeile pro passender Seite mit Titel, Space, letzter Bearbeitung und Datum. Leser können nach der neuesten Änderung sortieren.

## Eine nützliche, begrenzte Suche

Wählen Sie die Ergebniszahl passend zu Ihrer Übersicht. Die Tabelle speichert Ihre Sucheinstellungen; nach Änderungen an den Quellinhalten können Sie die Ergebnisse aktualisieren.

### Ergebnislimit

Der Editor startet mit 50 Ergebnissen. Wählen Sie je nach Ansicht 25, 50, 100, 250, 500 oder 1.000 Ergebnisse.

### Aktualisieren

Abfrage und sichtbare Spalten werden mit der Makrokonfiguration gespeichert. Aktuelle Ergebnisse werden bis zu fünf Minuten lang wiederverwendet. Mit Aktualisieren laden Sie passende Inhalte sofort neu.

### Andere Datenquelle

Verwenden Sie Page Properties für Schlüssel-Wert-Daten in einem Page-Properties-Makro, nicht für normale Felder von Confluence-Inhalten.

VERWANDTE INHALTE

## Die richtige Live-Quelle wählen

Nutzen Sie Page Properties für strukturierte Schlüssel-Wert-Daten über mehrere Seiten. Nutzen Sie Native Confluence-Tabellen, wenn die zu erweiternde Tabelle bereits auf einer Seite steht.

[**Page Properties** Strukturierte Schlüssel-Wert-Daten aus mehreren Confluence-Seiten bündeln.](https://simpleasyty.com/de/simple-tables/docs/page-properties/)[**Native Confluence-Tabellen** Eine Tabelle erweitern, die bereits auf der Seite vorhanden ist.](https://simpleasyty.com/de/simple-tables/docs/confluence-tables/)
