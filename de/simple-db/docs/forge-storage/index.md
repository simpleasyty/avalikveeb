---
url: https://simpleasyty.com/de/simple-db/docs/forge-storage/
language: de
---

SPEICHERUNG & DATENSCHUTZ

# Speicherung in Forge

Erfahren Sie, was Simple DB in Forge SQL, Forge KVS und im Browser speichert und was ein Seitenmakro oder Export tatsächlich enthält.

## Zwei Speicher, ein Arbeitsbereich

SQL Studio und Seitenmakros nutzen die Daten derselben Installation. Forge SQL speichert die relationale Datenbank; Forge KVS enthält den Katalog und ergänzende App-Datensätze. Eine Ergebnisansicht ändert die Darstellung, nicht die Speicher-Engine.

## Welche Daten wo gespeichert werden

Nutzen Sie diese Übersicht zur Prüfung der Datenverarbeitung oder zur Planung eines Imports.

| Daten | Speicherort | Zweck |
| --- | --- | --- |
| SQL-Tabellen, Views und Zeilen | Forge SQL | Relationale Daten für Abfragen in Studio und Makros. |
| Gespeicherte Abfragen, Projekte und Ansichtsvorlagen | Forge KVS | Katalogdatensätze und wiederverwendbare Anzeigeeinstellungen. |
| Berechtigungen und Hintergrundprozesse | Forge KVS | Objektzugriff, eingereihte Aufgaben und Fortschrittsdaten. |
| Teile eines SQL-Hintergrunduploads | Forge KVS | Zwischengespeicherter SQL-Inhalt für den Importprozess. |
| Makrokonfiguration | Confluence-Seite | Quellverweise, Parameter und Anzeigeeinstellungen; keine Datenbankkopie. |
| Arbeitsbereichsstatus | Browserspeicher | Offene Tabs, SQL-Entwürfe und UI-Zustand; geladene Ergebnisse werden dort nicht dauerhaft gespeichert. |
| CSV- und SQL-Downloads | Ihr gewähltes Ziel | Dateien, die Sie außerhalb des Forge-Speichers verwalten. |

## Getrennte Installationen, getrennte Datenbanken

Eine Confluence- und eine Jira-Installation teilen keine Datenbank. Eine Installation auf einer anderen Site kopiert Ihre Tabellen nicht dorthin. Ein Makro verweist auf eine Quelle seiner Installation; das Kopieren einer Seite ist keine Datenbankmigration.

## SQL-Importe schreiben in diese Speicher

Ein Hintergrundimport legt SQL-Uploadteile zunächst in Forge KVS ab und führt die Anweisungen dann in Forge SQL aus. Der Aufgabenfortschritt wird getrennt von den betroffenen Zeilen gespeichert. Ein Upload mit 100 % bedeutet nicht, dass die SQL-Ausführung abgeschlossen ist. Bei einem Fehler bleiben zuvor erfolgreich ausgeführte Anweisungen übernommen.

## Was Exporte erhalten

CSV exportiert Abfrageergebnisse, keine wiederherstellbare Datenbank. Export SQL lädt den Editortext herunter; Copy DDL liefert eine Schemadefinition ohne Zeilen. Berücksichtigen Sie Struktur, Daten und ergänzende Konfiguration bei der Wiederherstellungsplanung. Ein Makro oder eine gespeicherte Ergebnisansicht ist kein Backup.

## Zugriff, Datenresidenz und Kapazität prüfen

Eine Seite zu teilen und Quellzugriff zu gewähren sind getrennte Entscheidungen. Versteckte Spalten schützen ausgewählte Daten nicht. Datenresidenz erläutert den Standort, Zugriffskontrolle die Berechtigungen und Kapazität und Leistung die Installationsgrenzen und Messergebnisse.

- [Datenresidenz](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [Zugriffskontrolle](https://simpleasyty.com/de/simple-db/docs/access-control/)

- [Kapazität und Leistung](https://simpleasyty.com/de/simple-db/docs/capacity-and-performance/)

## Weiterlesen

- [**Datenresidenz** Erfahren Sie, wo App-Daten gespeichert werden, was Administratoren prüfen können und welche Bereiche gesondert bewertet werden müssen.](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [**Datenbankzuverlässigkeit und SQL-Grenzen** Erfahren Sie mehr über Atlassians Datenbankisolation, Sicherungen und die gemeinsamen Grenzen einer Installation.](https://simpleasyty.com/de/simple-db/docs/storage-and-limits/)

- [**SQL und Daten importieren und exportieren** Laden Sie kompatible SQL-Skripte in Studio und exportieren Sie SQL-Text oder Abfrageergebnisse.](https://simpleasyty.com/de/simple-db/docs/sql-import-export/)

- [**Hintergrundprozesse** Arbeiten Sie weiter, während längere SQL-Abläufe und Vorlagenaufträge im Hintergrund fortschreiten.](https://simpleasyty.com/de/simple-db/docs/processes/)

- [**Zugriff auf Datenbankobjekte verwalten** Steuern Sie, wer Tabellen, Views, Abfragen und Projekte lesen und ändern darf.](https://simpleasyty.com/de/simple-db/docs/access-control/)

[Offizielle Atlassian-Dokumentation](https://developer.atlassian.com/platform/forge/storage-reference/sql/)
