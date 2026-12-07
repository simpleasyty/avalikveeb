---
url: https://simpleasyty.com/de/simple-tables/docs/grouping/
language: de
---

ANZEIGE

# Gruppierung

Ordnen Sie Zeilen in aufklappbaren Gruppen, damit Leser zuerst den Überblick sehen und bei Bedarf Details öffnen können.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134610963)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Tabelle gruppieren

Wählen Sie die Spalten für Ihre Gruppen und speichern Sie bei Bedarf eine Startansicht für Leser.

- 1

### Gruppierung aktivieren

Öffnen Sie in den Makroeinstellungen Anzeige und aktivieren Sie Gruppierung. Speichern Sie das Makro, damit die Funktion in der veröffentlichten Tabelle verfügbar ist.

- 2

### Spalte auswählen

Wählen Sie das Gruppierungssymbol in einer Spaltenüberschrift, etwa Team. Jeder unterschiedliche Wert wird zu einer aufklappbaren Gruppe.

- 3

### Bei Bedarf eine weitere Ebene hinzufügen

Gruppieren Sie nach einer zweiten Spalte, etwa Status. Die Tabelle zeigt nun Team → Status → Zeilen. Wählen Sie eine gruppierte Spalte erneut, um diese Ebene zu entfernen.

- 4

### Startansicht speichern

Richten Sie die Gruppierung in der Vorschau der Makroeinstellungen ein und speichern Sie das Makro, wenn Leser sie beim Laden sehen sollen. Änderungen von Lesern bleiben in ihrer eigenen Ansicht.

## Beispiel: Arbeit nach Team und Status sehen

Gruppieren Sie zuerst nach Team, dann nach Status. Leser sehen, wie viele Aufgaben jedes Team in Offen, In Arbeit und Erledigt hat, und können die einzelnen Aufgaben durch Aufklappen prüfen.

Erste Ebene: Team

Jedes Team wird zu einer aufklappbaren Gruppe.

Zweite Ebene: Status

Innerhalb jedes Teams werden Aufgaben nach Offen, In Arbeit und Erledigt gruppiert.

Aufgaben prüfen

Öffnen Sie eine Gruppe, um ihre Aufgaben zu sehen.

## Gruppierungssymbole verstehen

Jede geeignete Spaltenüberschrift hat neben der Sortierung ein eigenes Gruppierungssymbol. Ist es aktiv, zeigt es seine Position an: 1 ist die äußerste Gruppe, 2 die nächste Ebene. Wählen Sie es erneut, um diese Gruppierungsebene zu entfernen.

Passende blaue, violette, türkise und bernsteinfarbene Akzente verbinden die Symbole mit dezent eingefärbten Gruppenzeilen. Sie passen sich an den hellen und dunklen Modus an. Eigene Spaltenfarben und Farben für Gruppenzusammenfassungen haben Vorrang.

## Eine nützliche Zahl je Gruppe anzeigen

Wählen Sie unter Spalten für die gewünschte Spalte eine Gruppenaggregation. Count und Count distinct funktionieren für verschiedene Spaltentypen; Zahlenspalten bieten auch Summe, Durchschnitt, Minimum und Maximum. Die Gruppenzeile zeigt das konfigurierte Ergebnis.

## Gut zu wissen

So verhalten sich Gruppierung, Paginierung und Pivot-Ansichten zusammen.

### Zeilen ordnen

Gruppierung ordnet Zeilen. Verwenden Sie Filter, wenn nur bestimmte Zeilen enthalten sein sollen.

### Große Gruppen

Die Paginierung zählt Gruppen der obersten Ebene und hält aufgeklappte Zeilen bei ihrer Gruppe. Große Gruppen zeigen weitere Kindzeilen in Schritten von 50; Berechnungen und Exporte verwenden weiterhin alle Zeilen.

### Pivot-Tabellen

Pivot-Tabellen verwenden einen eigenen Zusammenfassungsmodus. Beim Aktivieren eines Pivots wird die Gruppierung entfernt.

WEITERFÜHRENDE EMPFEHLUNGEN

## Tabelle weiter gestalten

Vergleichen Sie Gruppen mit Aggregationen oder kombinieren Sie Gruppierung mit Sortierung und Filtern.

[**Spaltenaggregationen** Zeigen Sie Summen, Anzahlen und andere Zusammenfassungen für gruppierte Daten.](https://simpleasyty.com/de/simple-tables/docs/column-aggregation/)[**Sortierung** Legen Sie eine hilfreiche Reihenfolge für Zeilen und Gruppen fest.](https://simpleasyty.com/de/simple-tables/docs/sorting/)[**Filter** Legen Sie fest, welche Zeilen in der Ansicht enthalten sind.](https://simpleasyty.com/de/simple-tables/docs/filters/)
