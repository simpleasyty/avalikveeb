---
url: https://simpleasyty.com/de/simple-db/docs/sql-import-export/
language: de
---

ERSTE SCHRITTE

# SQL und Daten importieren und exportieren

Laden Sie kompatible SQL-Skripte in Studio und exportieren Sie SQL-Text oder Abfrageergebnisse.

## SQL-Datei importieren

Im SQL-Editor Import SQL wählen und eine .sql-Datei auswählen. Geeignete kleine Dateien ersetzen den Editorinhalt zur Prüfung, ohne SQL auszuführen. Große Dateien werden außerhalb des Editors vorbereitet und als Hintergrundimport angeboten. Fortschritt von Vorbereitung und Upload verfolgen; bei Bedarf abbrechen, bevor der Import in die Warteschlange aufgenommen wird. Bei Hintergrundimporten bleibt das aktuelle SQL im Editor erhalten.

## Daten aus einer anderen Datenbank übernehmen

Exportieren Sie kompatible CREATE-TABLE- und INSERT-Anweisungen aus der Quelldatenbank. Passen Sie das Skript an den MySQL/TiDB-Dialekt von Forge SQL an und testen Sie zuerst eine kleine Auswahl. Entfernen Sie nicht unterstützte Fremdschlüssel, Transaktionssteuerung, Datenbankauswahl und herstellerspezifische Syntax. Dies ist ein Skriptimport, keine Live-Verbindung oder automatische Konvertierung beliebiger Datenbank-Dumps.

## Import ausführen und prüfen

Die geprüften Anweisungen der Reihe nach ausführen. Ein SQL-Hintergrundimport stoppt beim ersten SQL-Fehler; frühere Anweisungen bleiben festgeschrieben. Abgeschlossene Anweisungen, betroffene Zeilen und die letzte oder fehlgeschlagene Anweisung unter Processes verfolgen. Ein abgeschlossener Upload bedeutet nicht, dass die SQL-Ausführung abgeschlossen ist. Zeilenanzahl und Werte mit Abfragen der importierten Tabellen prüfen.

## SQL oder Tabellenergebnisse exportieren

Export SQL lädt den aktuellen Editorinhalt als .sql-Datei herunter; es erzeugt keinen vollständigen Datenbank-Dump. Fragen Sie für einen Datenexport die Zeilen ab und verwenden Sie Export CSV in den Ergebnissen. Die CSV enthält Ergebniszeilen, keine Tabellendefinitionen, Berechtigungen oder vollständig wiederherstellbare Datenbank.

## Weiterlesen

- [**Datenresidenz** Erfahren Sie, wo App-Daten gespeichert werden, was Administratoren prüfen können und welche Bereiche gesondert bewertet werden müssen.](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [**Speicherung in Forge** Erfahren Sie, was Simple DB in Forge SQL, Forge KVS und im Browser speichert und was ein Seitenmakro oder Export tatsächlich enthält.](https://simpleasyty.com/de/simple-db/docs/forge-storage/)

- [**Datenbankzuverlässigkeit und SQL-Grenzen** Erfahren Sie mehr über Atlassians Datenbankisolation, Sicherungen und die gemeinsamen Grenzen einer Installation.](https://simpleasyty.com/de/simple-db/docs/storage-and-limits/)

- [**Hintergrundprozesse** Arbeiten Sie weiter, während längere SQL-Abläufe und Vorlagenaufträge im Hintergrund fortschreiten.](https://simpleasyty.com/de/simple-db/docs/processes/)

- [**Zugriff auf Datenbankobjekte verwalten** Steuern Sie, wer Tabellen, Views, Abfragen und Projekte lesen und ändern darf.](https://simpleasyty.com/de/simple-db/docs/access-control/)
