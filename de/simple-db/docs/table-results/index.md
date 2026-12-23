---
url: https://simpleasyty.com/de/simple-db/docs/table-results/
language: de
---

SEITENMAKROS & ANSICHTEN

# Tabellenansicht konfigurieren

SQL-Ergebnisse mit vertrauten Tabellenfunktionen suchen, filtern, gruppieren, formatieren und bearbeiten.

## Such- und Filterfunktionen für Leser wählen

Unter Display mit Search & Filter bar festlegen, welche Bedienelemente Leser verwenden dürfen. Die vier Optionen gelten seit Simple DB 4.6.0 für Tabellen- und Kartenansichten.

| Option in der App | Bedienung für Leser |
| --- | --- |
| Search & filter | Zwischen Textsuche und strukturierten Filtern wechseln. |
| Search only | Textsuche ohne Filtereditor verwenden. |
| Filter only | Strukturierte Filter ohne Textsuche verwenden. |
| Hidden | Die Leiste ist für Leser ausgeblendet. |

## Startmodus und Bedingungen speichern

Bei Search & filter bestimmt Default view, ob die Ansicht im Modus Search oder Filter startet. Suchtext oder Filterbedingungen in der Vorschau festlegen, die Einstellungen übernehmen und die Ansicht an der Quelle oder im Makro speichern.

Filter unterstützen typisierte Bedingungen, UND/ODER-Gruppen und relative Datumswerte. Wenn Default view auf Filter steht und gespeicherte Bedingungen vorhanden sind, hält Hide for readers diese Bedingungen aktiv, ohne die Leiste anzuzeigen. Das Ausblenden von Bedienelementen oder Feldern beschränkt nicht den Zugriff auf geladene Daten.

## Geladene Ergebnisse filtern

Suche und Filter gelten über alle Ergebnisseiten für die bereits durch SQL geladenen Zeilen. Sie durchsuchen nicht die gesamte Datenbank und laden keine weiteren Zeilen. In veröffentlichten Makros bleiben Änderungen der Leser lokal und überschreiben keine gespeicherten Standardwerte. Für andere Datensätze SQL oder Parameter ändern.

## Spalten und Werteformate

Ordnen Sie Spalten per Ziehen, ändern Sie Überschriften und wählen Sie sichtbare Spalten. Stellen Sie Text, Zahl, Datum, Boolean oder Enum ein. Zahlen unterstützen Währung, Prozent, Genauigkeit und Fortschrittsbalken; Datumswerte lokale, ISO- oder eigene Formate. Confluence-Benutzer, Seiten und Bereiche verwenden Atlassian-Felder.

## Gruppierung und Zusammenfassungen

Gruppieren Sie nach einer oder mehreren Spalten. Gruppen zeigen Datensatzanzahl und numerische Zusammenfassungen: Summe, Durchschnitt, Minimum und Maximum. Gruppierung deaktiviert die Zeilenbearbeitung.

## Leserfunktionen und CSV

Konfigurieren Sie Sortierung, Zeilennummern, Aktualisieren und Seitengröße. Seitennavigation und Filter arbeiten mit geladenen Ergebnissen. CSV verwendet gefilterte Zeilen, sichtbare Spalten, Überschriften und Formate; es ist kein vollständiger Datenbankexport.

## Berechtigte Zeilen bearbeiten

Inline- oder Formularbearbeitung, Einfügen und Löschen sind nur möglich, wenn die Quelle eine beschreibbare physische Tabelle mit Primärschlüssel ist und der Betrachter berechtigt ist. Eine andere Darstellungsart gewährt keinen Schreibzugriff.

## Ergebnisansichten wiederverwenden

Erstellen Sie Ergebnisansichten mit eigenen Layouts und Einstellungen. Heften Sie eine Ansicht mit Schreibberechtigung an eine gespeicherte Quelle an; Entwürfe bleiben lokal in Studio. Makros können eine Quellvorlage kopieren; spätere Vorlagenänderungen aktualisieren bestehende Makros nicht automatisch.

## Alle Anzeigeoptionen konfigurieren

Die Anleitung zu Ergebnisansichten erklärt schreibgeschützte Vorschau, Name, Description, Visualization sowie Display, Columns und gegebenenfalls Editing. Nach Apply den Entwurf an Abfrage oder Tabelle speichern. Search & Filter, Sorting, Grouping, Row numbering, Page size, optionales Refresh und CSV sind unabhängige Anzeigeoptionen. Versteckte Spalten und Bedienelemente sind keine Zugriffsregeln.

Eine bestehende Filterbedingung anklicken, um sie zu bearbeiten. Eine farbige Markierung in der Spaltenüberschrift kennzeichnet einen aktiven Filter. In einem veröffentlichten Makro wirken Suche und Filter lokal auf geladene Zeilen, ohne das gesamte Makro neu zu laden oder seine gespeicherten Standardwerte zu ändern. Für andere Datenbankzeilen die SQL-Quelle oder Parameter ändern.
