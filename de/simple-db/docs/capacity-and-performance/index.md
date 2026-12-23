---
url: https://simpleasyty.com/de/simple-db/docs/capacity-and-performance/
language: de
---

SPEICHERUNG & DATENSCHUTZ

# Kapazität, Grenzen und gemessene Leistung

Simple DB-Workloads anhand geprüfter Forge-Grenzen, Anwendungsschutz und gemessener SQL-Importwerte planen.

## Was die Ergebnisse belegen

Geprüft am 26. November 2026. Plattformgrenzen, Schutzgrenzen der Anwendung und gemessene Leistung sind unterschiedliche Größen. Ein erfolgreicher Import belegt weder die maximale Datenbankgröße noch die unterstützte Zahl gleichzeitiger Nutzer.

Ein Live-Import in Confluence development über den Forge-Tunnel verarbeitete 100.000 Zeilen mit exakter Integritätsprüfung. Drei zusätzliche lokale Durchläufe prüften Vorbereitung und simulierte Stapelausführung. Gleichzeitige Live-Importe, Produktionsdurchsatz und Service-Level-Perzentile sind noch nicht nachgewiesen.

## Forge SQL-Grenzen in production

Diese Atlassian-Grenzen gelten gemeinsam für die gesamte Installation, nicht je Seite oder Makro. Sie sind keine Durchsatzzusage für Simple DB. Die Quellen wurden am oben genannten Datum geprüft.

| Ressource | Umgebung | Grenze | Einheit |
| --- | --- | --- | --- |
| SQL-Speicher | production | 1 | GiB |
| Physische Tabellen | production | 200 | Tabellen |
| DML-Rate | production | 150 | Anfragen / s |
| DDL-Rate | production | 25 | Anfragen / min |
| Gemeinsames Abfragezeitbudget | production | 62,5 | s / min |
| SQL-Anfrage | production | 1 | MiB |
| SQL-Antwort | production | 4 | MiB |

- [Atlassian: Forge SQL-Grenzen](https://developer.atlassian.com/platform/forge/limits-sql/)

## KVS- und Aufrufbudgets

Atlassian dokumentiert 240 KiB je KVS-Wert, 1.000 KVS-Anfragen pro Sekunde sowie getrennte Lese- und Schreibbudgets von 4.000 Einheiten pro Minute. Größen werden auf 10-KB-Einheiten aufgerundet; die Zahl der Aufrufe allein beschreibt den Speicherverbrauch nicht.

Für Frontend-invoke-Anfragen gilt eine Grenze von 500 KB. SQL-, KVS- und Aufrufbudgets müssen gemeinsam betrachtet werden; keines misst die Darstellungskapazität des Browsers.

- [Atlassian: KVS-Grenzen und Größenrundung](https://developer.atlassian.com/platform/forge/limits-kvs-ce/)

- [Atlassian: Aufrufgrenzen](https://developer.atlassian.com/platform/forge/limits-invocation/)

## Schutzgrenzen des Simple DB-Imports

Diese Grenzen stammen aus der Importimplementierung. Eine Datei kann das Budget für vorbereitetes JSON erreichen, bevor ihre ursprüngliche Größe 32 MiB erreicht. Drei parallele Upload-Anfragen bedeuten weder drei parallele SQL-Ausführungen noch drei unterstützte Nutzer.

- Übergroße einfache INSERT INTO … VALUES-Anweisungen können geteilt werden; beliebig großes SQL nicht.

- Anweisungen laufen in Reihenfolge. Beim ersten Fehler stoppt der Import; frühere Änderungen bleiben gespeichert.

- Prüfpunkte zielen auf kurze Stapel, garantieren jedoch keine UI-Aktualisierung alle acht Sekunden. Eine Plattformunterbrechung zwischen Commit und Prüfpunkt kann ein ungewisses Ergebnis hinterlassen; nicht idempotente Skripte nicht blind erneut ausführen.

| Anwendungsgrenze | Konfigurierter Wert |
| --- | --- |
| Datei im interaktiven Editor | 1 MiB |
| Quelldatei für Hintergrundimport | 32 MiB |
| Vorbereitetes JSON / Teile / ausführbare Anweisungen | 32 MiB / 600 / 100.000 |
| Zeichen je SQL-Anweisung | 32.768 |
| JSON je Teil / parallele Teil-Uploads | 120 KiB / 3 |
| Anweisungen je Prüfpunkt / Stapelzeitbudget | 20 / 8 s |
| Aufbewahrung zwischengespeicherter Uploads | 30 Tage |

## Live-Import: gemessenes Ergebnis

Ein Durchlauf am 26. November 2026 verwendete Confluence development mit Forge-Tunnel: 14.534.889 Byte SQL, 125 Upload-Teile, ein CREATE und 1.000 INSERT-Anweisungen mit jeweils 100 Zeilen.

Das Messfenster beginnt beim Einreihen des Prozesses und endet mit Completed. Es umfasst Wartezeit und Ausführung, jedoch weder Upload noch Vorbereitung. Getestet wurde vor parallelen Uploads und kürzeren Prüfpunkten; die Messung bewertet diese späteren Optimierungen nicht.

- Zeichenketten mit Anführungszeichen, Kommas und Semikolons wurden in drei gespeicherten Datensätzen geprüft.

- Die isolierte Testtabelle wurde nach der Prüfung entfernt.

- Dies sind abgeleitete Mittelwerte eines Durchlaufs, keine Spitzenraten, p95-Latenzen oder tatsächlichen SQL-API-Aufrufzahlen. Katalog- und Berechtigungsarbeit wurde nicht separat gemessen. Aus dem Verhältnis zur Grenze von 150 RPS lässt sich keine freie Plattformkapazität ableiten.

| Beobachtung | Ergebnis |
| --- | --- |
| Abgeschlossene Skriptanweisungen | 1.001 / 1.001 |
| Zeilen / eindeutige IDs | 100.000 / 100.000 |
| ID-Bereich / Prüfsumme | 1–100.000 / 5.000.050.000 |
| Einreihung → Completed | 518,338 s (8 Min. 38,338 s) |
| Mittlere Zeilen pro Sekunde im Messfenster | 192,92 |
| Mittlere Skriptanweisungen pro Sekunde im Messfenster | 1,931 |
| Fehlende Zeilen / doppelte IDs | 0 / 0 |

## Lokale Wiederholbarkeit: drei Durchläufe

Jeder Durchlauf nutzte den aktuellen Importplaner, simuliertes SQL und KVS im Arbeitsspeicher auf einer Apple-M4-Workstation mit 16 GiB RAM, macOS und Node.js v22.16.0. Die Zeiten messen ausschließlich die Vorbereitung in Millisekunden. MiB-Bezeichnungen sind ungefähre generierte Workloads; die exakte SQL-Bytezahl steht daneben. Live-Datenbankschreibvorgänge werden nicht gemessen.

- Alle drei Testsuiten bestanden: sieben Szenarien je Lauf, insgesamt 21 Szenarioausführungen.

- Jede Prüfpunkt-Simulation verarbeitete 9.381 Anweisungen in 470 Stapeln ohne fehlende oder doppelte Anweisungen.

- Geprüft wurden übergroße und abgeschnittene Eingaben, zu viele Anweisungen und Upload-Fehler, nach denen keine Ausführung eingereiht werden darf. Simulierte Ausführungsgeschwindigkeit ist kein Forge SQL-Durchsatz.

| Workload | SQL-Bytes | Lauf 1 / 2 / 3 (ms) | Median (ms) | Anweisungen | Teile |
| --- | --- | --- | --- | --- | --- |
| Skript ≈1 MiB | 1.043.294 | 20 / 18 / 19 | 19 | 671 | 9 |
| Skript ≈14 MiB | 14.595.725 | 202 / 220 / 214 | 214 | 9.381 | 121 |
| Skript ≈31 MiB | 32.329.336 | 449 / 476 / 452 | 452 | 20.771 | 267 |
| Ein INSERT, 120.000 Zeilen | 15.968.933 | 309 / 321 / 328 | 321 | 489 | 163 |

## Reproduzieren und Integrität prüfen

Eine eigene Nichtproduktionsinstallation und eindeutig benannte Testtabellen verwenden. App-Revision, Bereitstellungsmodus, Dateigröße, Zeilenbreite, Indizes, Anweisungszahl, Zeilen je INSERT, freien Speicher und gleichzeitige Jobs dokumentieren.

Vorbereitung, Upload, Wartezeit und Ausführung getrennt messen. Ergebnis per SQL prüfen, Beispielwerte kontrollieren und nur die vom Test erzeugten Tabellen entfernen. Für ganzzahlige IDs 1–100.000 werden 100.000 Zeilen, 100.000 eindeutige IDs und die Prüfsumme 5.000.050.000 erwartet.

```sql
SELECT COUNT(*) AS row_count,
       COUNT(DISTINCT id) AS unique_ids,
       MIN(id) AS min_id, MAX(id) AS max_id,
       SUM(id) AS id_sum
FROM your_isolated_test_table;
```

## Vor einer Kapazitätszusage

Bereitgestellte Tests ohne Tunnel mit 1, 14 und 32 MiB wiederholen, dann mit einem, drei und fünf Jobs mit unterschiedlichen berechtigten Konten in derselben Installation. Zehn Importe nacheinander ausführen, normale Lesezugriffe während des Schreibens testen sowie Abbruch, Schließen des Browsers, Drosselung und Ausführungsunterbrechungen prüfen.

Vorab workloadbezogene Ziele für Antwort- und Abschlusszeiten vereinbaren. Stichprobenumfang, p50/p95-Zeiten, Fehler- und Drosselungsraten, Integrität, Abfragezeitbudget sowie KVS- und Aufrufverbrauch veröffentlichen. Faire Verteilung und Ressourcenstabilität über Wiederholungen prüfen.

Diese Live-Tests für Parallelität und Dauerlast stehen noch aus. Heute ist lediglich belegt, dass ein Entwicklungsimport mit 100.000 Zeilen korrekt abgeschlossen wurde; es wird keine Kapazität für gleichzeitige Importe oder Produktions-SLA zugesagt.
