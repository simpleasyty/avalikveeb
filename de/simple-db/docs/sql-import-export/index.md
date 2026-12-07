---
url: https://simpleasyty.com/de/simple-db/docs/sql-import-export/
language: de
---

ERSTE SCHRITTE

# SQL und Daten importieren und exportieren

Laden Sie kompatible SQL-Skripte in Studio und exportieren Sie SQL-Text oder Abfrageergebnisse.

## SQL-Datei importieren

Wählen Sie im SQL-Editor Import SQL und eine .sql-Datei. Der Dateiinhalt ersetzt den Editorinhalt; der Import allein führt kein SQL aus. Prüfen Sie Anweisungen, Objekte und Berechtigungen vor Run.

## Daten aus einer anderen Datenbank übernehmen

Exportieren Sie kompatible CREATE-TABLE- und INSERT-Anweisungen aus der Quelldatenbank. Passen Sie das Skript an den MySQL/TiDB-Dialekt von Forge SQL an und testen Sie zuerst eine kleine Auswahl. Entfernen Sie nicht unterstützte Fremdschlüssel, Transaktionssteuerung, Datenbankauswahl und herstellerspezifische Syntax. Dies ist ein Skriptimport, keine Live-Verbindung oder automatische Konvertierung beliebiger Datenbank-Dumps.

## Import ausführen und prüfen

Führen Sie die geprüften Anweisungen der Reihe nach aus. Jede wird unabhängig bestätigt; ein späterer Fehler macht vorherige Änderungen nicht rückgängig. Verwenden Sie bei längeren Abläufen die Hintergrundoption und prüfen Sie die Einzelergebnisse in Processes. Kontrollieren Sie anschließend Zeilenanzahl und Werte.

## SQL oder Tabellenergebnisse exportieren

Export SQL lädt den aktuellen Editorinhalt als .sql-Datei herunter; es erzeugt keinen vollständigen Datenbank-Dump. Fragen Sie für einen Datenexport die Zeilen ab und verwenden Sie Export CSV in den Ergebnissen. Die CSV enthält Ergebniszeilen, keine Tabellendefinitionen, Berechtigungen oder vollständig wiederherstellbare Datenbank.

## Weiterlesen

- [**Datenresidenz** Erfahren Sie, wo App-Daten gespeichert werden, was Administratoren prüfen können und welche Bereiche gesondert bewertet werden müssen.](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [**Speicherung in Forge** Erfahren Sie, was Simple DB in Forge SQL, Forge KVS und im Browser speichert und was ein Seitenmakro oder Export tatsächlich enthält.](https://simpleasyty.com/de/simple-db/docs/forge-storage/)

- [**Datenbankzuverlässigkeit und SQL-Grenzen** Erfahren Sie mehr über Atlassians Datenbankisolation, Sicherungen und die gemeinsamen Grenzen einer Installation.](https://simpleasyty.com/de/simple-db/docs/storage-and-limits/)

- [**Hintergrundprozesse** Arbeiten Sie weiter, während längere SQL-Abläufe und Vorlagenaufträge im Hintergrund fortschreiten.](https://simpleasyty.com/de/simple-db/docs/processes/)

- [**Zugriff auf Datenbankobjekte verwalten** Steuern Sie, wer Tabellen, Views, Abfragen und Projekte lesen und ändern darf.](https://simpleasyty.com/de/simple-db/docs/access-control/)
