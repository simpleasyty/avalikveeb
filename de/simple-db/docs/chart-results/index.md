---
url: https://simpleasyty.com/de/simple-db/docs/chart-results/
language: de
---

DIAGRAMME

# Diagramme aus SQL-Ergebnissen

Abfrageergebnisse als wiederverwendbare Diagramme darstellen. Mit Suggested Charts beginnen, Daten und Darstellung verfeinern und die Ansicht auf einer Confluence-Seite teilen.

## Vom Abfrageergebnis zur hilfreichen Antwort

Eine Chart-Ansicht stellt die Zeilen einer Tabelle, SQL-View oder Abfrage dar. Damit lassen sich Kategorien vergleichen, Trends verfolgen, Verteilungen prüfen und Beziehungen zwischen Zahlen untersuchen. Mehrere benannte Chart-Ansichten können neben einer detaillierten Table-Ansicht derselben Quelle bestehen.

Der mit Simple DB 4.2.0 eingeführte Diagrammeditor bietet die Registerkarten Suggested, Data, Chart und Style. Chart ist für Leseergebnisse ohne gesonderten Charts-Funktionsschalter verfügbar. SQL-Schreibvorgänge verwenden Ausführungsrückmeldungen statt eines Diagramms.

## Die erste Chart-Ansicht erstellen

In SQL Studio eine Tabelle öffnen oder eine SELECT-Abfrage ausführen. Über den Ergebnissen New view (+) und dann Chart wählen. Einen aussagekräftigen Namen und bei Bedarf eine Beschreibung eingeben. Im Einstellungsbereich stehen das Live-Diagramm und seine Datentabelle neben dem Editor.

Unter Suggested eine Idee mit einer passenden Frage wählen: Betrag pro Monat, Datensätze nach Status oder eine Rangfolge nach Kategorie. Vorschau und Berechnung prüfen und dann Apply wählen. Eine vorhandene Ergebnisansicht per Doppelklick auf ihren Tab erneut konfigurieren.

- [So funktioniert Suggested Charts](https://simpleasyty.com/de/simple-db/docs/suggested-charts/)

## Vier Registerkarten, ein Diagramm

Alle Registerkarten bearbeiten denselben Entwurf. Eine Änderung an Gruppierung oder Filtern aktualisiert Vorschau und Datentabelle.

| Registerkarte | Zweck |
| --- | --- |
| Suggested | Fertige Ideen und alternative Darstellungen mit Miniaturvorschau und Begründung erkunden. |
| Data | Gruppen, Datumsperioden, Berechnungen, Filter, Sortierung und Top N wählen. |
| Chart | Auto oder einen Diagrammtyp wählen, die Eignung prüfen und Achsen, Werte sowie Serien zuordnen. |
| Style | Diagrammtitel, Farben, Beschriftungen, Achsen, Legende und Zahlenformat einstellen. |

## Die Zeilen hinter der Darstellung prüfen

Die Tabelle unter der Editorvorschau zeigt die aus den Diagrammeinstellungen entstandenen Daten. Gruppen aufklappen, um ihre beitragenden Zeilen und Summen zu prüfen. Über die Spaltenköpfe lässt sich direkt gruppieren, zusammenfassen, filtern und sortieren; diese Steuerelemente verwenden dieselben Einstellungen wie Data.

Der zusammenfassende Satz beschreibt das Diagramm in Worten. Seine verlinkten Teile führen zum jeweiligen Steuerelement. Undo macht Editoränderungen einschließlich übernommener Vorschläge rückgängig. Der Editor unterstützt bis zu 100 Schritte und Cmd/Strg+Z innerhalb des Editors.

## Anwenden und die wiederverwendbare Ansicht speichern

Apply aktualisiert die aktuelle Ergebnisansicht. Über das Speichersymbol ihres Studio-Tabs wird die Ansicht dauerhaft an der Quellabfrage oder Tabelle gespeichert. Ein Entwurf gehört bis zum Speichern zum aktuellen Tab; zum Speichern wiederverwendbarer Quellansichten ist Write erforderlich. Eine freie Abfrage zuerst speichern, wenn ihre Ansichten erhalten bleiben sollen.

Der Ansichtsname bezeichnet den Ergebnis-Tab. Der Diagrammtitel wird davon getrennt unter Style eingestellt. Das Speichern oder Entfernen einer gespeicherten Ansicht erhält die Tab-Reihenfolge; Entwürfe sind sichtbar gekennzeichnet. Gespeicherte Ansichten und den Standard unter Properties → Result views verwalten.

- [Ergebnisansichten speichern und verwalten](https://simpleasyty.com/de/simple-db/docs/result-views/)

## Das Diagramm auf einer Confluence-Seite zeigen

Das Simple DB-Makro einfügen, die Quelle und ihre gespeicherte Chart-Ansicht wählen oder beim Konfigurieren der Darstellung Chart auswählen. Parameter und Vorschau prüfen, das Makro speichern und die Seite veröffentlichen. Das Simple DB value-Makro dient einem einzelnen Inline-Wert.

Das Speichern einer wiederverwendbaren Quellansicht und eines Makros sind getrennte Vorgänge. Quellansichtsänderungen im Makroeditor benötigen Write und werden unabhängig von der Seitenveröffentlichung wirksam. Anonyme Seiten benötigen zusätzlich den ausdrücklichen Ablauf für öffentliches Lesen.

- [Ergebnisse auf einer Seite einbetten](https://simpleasyty.com/de/simple-db/docs/macros/)

- [Ergebnisse auf öffentlichen Seiten](https://simpleasyty.com/de/simple-db/docs/public-pages/)

## Den Datenumfang des Diagramms kennen

Diagrammberechnungen und Filter arbeiten mit dem geladenen SQL-Ergebnis. Sie laden keine fehlenden Datenbankzeilen und ändern die Quellabfrage nicht. WHERE und LIMIT bestimmen weiterhin, welche Datensätze SQL liefert. Ein Diagramm über ein begrenztes Ergebnis fasst diese Teilmenge zusammen.

Die Studio-Diagrammeinstellungen versuchen, die Abfrage für eine vollständigere Vorschau erneut auszuführen. Scheitert dies, weist ein Hinweis auf die ersten geladenen Zeilen als Vorschaugrundlage hin. Vor der Bewertung von Summen die Zeilenanzahl der Vorschau prüfen. Chart-Ansichten sind schreibgeschützt und bearbeiten keine Quelldatensätze.

- [Diagrammdaten vorbereiten und zusammenfassen](https://simpleasyty.com/de/simple-db/docs/chart-data/)

## Die Diagrammanleitungen entdecken

Mit Vorschlägen beginnen und für genauere Kontrolle die Referenzanleitungen nutzen.

- [Suggested Charts: Ideen entdecken und ausprobieren](https://simpleasyty.com/de/simple-db/docs/suggested-charts/)

- [Daten, Berechnungen und Filter](https://simpleasyty.com/de/simple-db/docs/chart-data/)

- [Diagrammtypen und Spaltenzuordnung](https://simpleasyty.com/de/simple-db/docs/chart-types/)

- [Diagramme gestalten und lesen](https://simpleasyty.com/de/simple-db/docs/chart-style/)

- [Praktische Diagrammbeispiele](https://simpleasyty.com/de/simple-db/docs/chart-examples/)
