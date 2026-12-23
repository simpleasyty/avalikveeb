---
url: https://simpleasyty.com/de/simple-db/docs/macros/
language: de
---

SEITENMAKROS & ANSICHTEN

# Simple-DB-Makros in Confluence einfügen

Betten Sie ein Abfrageergebnis oder einen einzelnen Live-Wert in eine Confluence-Seite ein.

## Wiederverwendbare Ansichten verwalten

Wählen Sie im Makroeditor eine Standardansicht oder eine benutzerdefinierte Ansicht. Speichern Sie mit New view das aktuelle Layout mit Namen und Beschreibung. Bearbeiten Sie eine benutzerdefinierte Ansicht, um sie zu aktualisieren oder nach Bestätigung zu löschen. Das Speichern einer Quellansicht erfordert Schreibzugriff und ist vom Speichern des Makros getrennt.

## Simple-DB-Makro

Fügen Sie das Simple-DB-Makro ein, um eine Tabelle, View oder gespeicherte Abfrage darzustellen. Wählen Sie die Quelle und eine Tabellen-, Diagramm-, Karten- oder Kennzahlendarstellung. Standardmäßig führt das Makro die Quelle mit den Rechten des aktuellen Lesers aus. Öffentliches Lesen erfordert eine ausdrückliche Makroeinstellung und eine anonym lesbare Seite.

## Simple-DB-Wertmakro

Fügen Sie Simple DB value in einen Satz ein, um einen einzelnen Wert aus einer Abfrage oder Tabelle anzuzeigen. Konfigurieren Sie Quelle und Wert und veröffentlichen Sie die Seite. Dieses Inline-Makro ist für einen Einzelwert statt einer Ergebnismenge gedacht.

## Eingebettete Inhalte verbunden halten

Makros verweisen auf Objekte der aktuellen Simple-DB-Installation. Wurde ein Objekt entfernt, bearbeiten Sie das Makro und wählen eine Ersatzquelle. Darstellungseinstellungen bleiben nach Möglichkeit erhalten.

## Darstellungen gezielt teilen

Eine SQL-View definiert eine Datenbankabfrage, eine Ergebnisansicht die Darstellung. Wiederverwendbare Ansichten an ihrer Quelle speichern, im Makroeditor auswählen und das Makro separat speichern. Normale Leserrechte und ausdrücklich aktiviertes anonymes Lesen sind unterschiedliche Zugriffsmodi. Vor öffentlicher Freigabe die entsprechende Anleitung lesen.

## Öffentliche Ergebnisse und Quellrechte

Ab Simple DB 5.0.0 kann ein Autor ein schreibgeschütztes Ergebnis ausdrücklich auf einer anonym lesbaren Confluence-Seite veröffentlichen. Seit 5.1.0 kann auch ein angemeldeter Besucher mit verweigertem Quellzugriff dieses autorisierte öffentliche Ergebnis sehen. App- und Quellrechte des Autors werden erneut geprüft; Besucher erhalten weder Rechte auf die zugrunde liegenden Objekte noch Zugang zu SQL Studio.

- [Ein öffentliches Ergebnis veröffentlichen](https://simpleasyty.com/de/simple-db/docs/public-pages/)
