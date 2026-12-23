---
url: https://simpleasyty.com/de/simple-db/docs/storage-and-limits/
language: de
---

ERSTE SCHRITTE

# Datenbankzuverlässigkeit und SQL-Grenzen

Erfahren Sie mehr über Atlassians Datenbankisolation, Sicherungen und die gemeinsamen Grenzen einer Installation.

## Eine von Atlassian verwaltete Datenbank

Forge stellt für jede App-Installation eine eigene Datenbank bereit. Atlassian verwaltet Infrastruktur und regelmäßige Sicherungen. Diese Plattform-Sicherungen sind keine Selbstbedienungs-Wiederherstellung in Simple DB; eine CSV-Datei kann keine vollständige Datenbank wiederherstellen.

## Kapazität pro Installation

Atlassian dokumentiert derzeit 200 Tabellen und 1 GiB gespeicherte Daten pro Produktionsinstallation. Diese Plattform-Gesamtgrenzen schließen appinterne Tabellen ein. Anfragen sind auf 1 MiB, Antworten auf 4 MiB begrenzt. Prüfen Sie vor großen Importen die aktuelle Forge-SQL-Referenz.

## SQL-Engine berücksichtigen

Verwenden Sie kompatibles MySQL/TiDB-SQL und führen Sie Anweisungen einzeln aus. JOINs werden unterstützt, Fremdschlüssel und Transaktionssteuerung nicht. Jede Anweisung wird unabhängig bestätigt. Teilen Sie große Vorgänge in kleinere Batches auf und prüfen Sie Fehler vor einem erneuten Versuch.

## Weiterlesen

- [**Datenresidenz** Erfahren Sie, wo App-Daten gespeichert werden, was Administratoren prüfen können und welche Bereiche gesondert bewertet werden müssen.](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [**Speicherung in Forge** Erfahren Sie, was Simple DB in Forge SQL, Forge KVS und im Browser speichert und was ein Seitenmakro oder Export tatsächlich enthält.](https://simpleasyty.com/de/simple-db/docs/forge-storage/)

- [**SQL und Daten importieren und exportieren** Laden Sie kompatible SQL-Skripte in Studio und exportieren Sie SQL-Text oder Abfrageergebnisse.](https://simpleasyty.com/de/simple-db/docs/sql-import-export/)

- [**Hintergrundprozesse** Arbeiten Sie weiter, während längere SQL-Abläufe und Vorlagenaufträge im Hintergrund fortschreiten.](https://simpleasyty.com/de/simple-db/docs/processes/)

- [**Zugriff auf Datenbankobjekte verwalten** Steuern Sie, wer Tabellen, Views, Abfragen und Projekte lesen und ändern darf.](https://simpleasyty.com/de/simple-db/docs/access-control/)

[Offizielle Atlassian-Dokumentation](https://developer.atlassian.com/platform/forge/storage-reference/sql/)
