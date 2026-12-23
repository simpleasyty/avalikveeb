---
url: https://simpleasyty.com/de/simple-db/docs/processes/
language: de
---

ERSTE SCHRITTE

# Hintergrundprozesse

Arbeiten Sie weiter, während längere SQL-Abläufe und Vorlagenaufträge im Hintergrund fortschreiten.

## Ausführung im Hintergrund fortsetzen

Verwenden Sie für SQL mit mehreren Anweisungen die Hintergrundoption. Die App erstellt einen Auftrag und öffnet Processes. Dort sehen Sie den Fortschritt und können in Studio weiterarbeiten. Auch Installation und Entfernung von Vorlagen verwenden Hintergrundaufträge.

## Was parallel läuft

Sie können weiterarbeiten, während Aufträge verarbeitet werden. Innerhalb eines SQL-Auftrags laufen die Anweisungen nacheinander, nicht gleichzeitig. Hintergrundarbeit teilt weiterhin die Forge-Kontingente der Installation und erweitert weder Kapazität noch Transaktionsunterstützung. Vermeiden Sie gleichzeitige Änderungen an denselben Tabellen.

## Fehler vor erneutem Versuch prüfen

Öffnen Sie den Auftrag in Processes und prüfen Sie Status und Einzelergebnisse. Verwenden Sie bei Bedarf die verfügbaren Aktionen zum Abbrechen oder Wiederholen. Abbrechen macht abgeschlossene Anweisungen nicht rückgängig; prüfen Sie vor einem erneuten Schreibvorgang, was bereits erfolgreich war.

## Upload, Ausführung und Teilabschluss unterscheiden

Große SQL-Dateien werden außerhalb des Editors vorbereitet und in begrenzten Teilen hochgeladen. Die Upload-Anzeige erlaubt Abbruch vor der Einreihung. Processes zeigt danach Ausführungsfortschritt, abgeschlossene Anweisungen, betroffene Zeilen und die letzte oder fehlgeschlagene Anweisung. Ein fertiger Upload ist keine fertige Ausführung. Beim ersten SQL-Fehler wird gestoppt; vorherige Commits bleiben bestehen. Bei Plattformunterbrechungen kann der letzte Schreibvorgang ungewiss sein.

## Weiterlesen

- [**Datenresidenz** Erfahren Sie, wo App-Daten gespeichert werden, was Administratoren prüfen können und welche Bereiche gesondert bewertet werden müssen.](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [**Speicherung in Forge** Erfahren Sie, was Simple DB in Forge SQL, Forge KVS und im Browser speichert und was ein Seitenmakro oder Export tatsächlich enthält.](https://simpleasyty.com/de/simple-db/docs/forge-storage/)

- [**Datenbankzuverlässigkeit und SQL-Grenzen** Erfahren Sie mehr über Atlassians Datenbankisolation, Sicherungen und die gemeinsamen Grenzen einer Installation.](https://simpleasyty.com/de/simple-db/docs/storage-and-limits/)

- [**SQL und Daten importieren und exportieren** Laden Sie kompatible SQL-Skripte in Studio und exportieren Sie SQL-Text oder Abfrageergebnisse.](https://simpleasyty.com/de/simple-db/docs/sql-import-export/)

- [**Zugriff auf Datenbankobjekte verwalten** Steuern Sie, wer Tabellen, Views, Abfragen und Projekte lesen und ändern darf.](https://simpleasyty.com/de/simple-db/docs/access-control/)
