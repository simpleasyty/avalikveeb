---
url: https://simpleasyty.com/de/simple-db/docs/card-results/
language: de
---

SEITENMAKROS & ANSICHTEN

# Kartenansicht konfigurieren

Stellen Sie Abfragezeilen als gut lesbare Karten oder kompakte Liste auf einer Confluence-Seite dar.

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

Karten verwenden dieselbe strukturierte Filterleiste wie Tabellen. Suche und Filter können Ergebnisspalten einschließlich der im Kartenlayout ausgelassenen Felder prüfen. Ein ausgeblendetes Feld ist keine Zugriffsbeschränkung. Sie gelten über alle geladenen Ergebnisseiten, setzen die Anzeige auf die erste Seite zurück und erhalten die Datensatzidentität für die Bearbeitung.

Änderungen von Lesern bleiben im veröffentlichten Makro lokal. Für andere Datenbankzeilen die SQL-Quelle oder Parameter ändern, statt nur das geladene Ergebnis zu filtern.

## Kartenlayout wählen

Karten können als Raster oder Liste angezeigt werden. Wählen Sie beim Raster die Karten pro Zeile, eine komfortable oder kompakte Dichte und eine umrandete, hervorgehobene oder schlichte Darstellung.

## Karteninhalte auswählen

Wählen Sie optional eine Titel- und Untertitelspalte und legen Sie die anzuzeigenden Felder sowie deren Reihenfolge fest. Leere Felder können ausgeblendet werden, damit Karten vorhandene Werte hervorheben.

## Lange Ergebnisse leichter durchsuchen

Kartenergebnisse sind paginiert. Die Seitengröße richtet sich nach Layout und Karten pro Zeile. Verwenden Sie eine gefilterte SQL-Abfrage, wenn die Seite nur eine bestimmte Teilmenge zeigen soll.

## Bearbeitung

Wenn die Quelle Zeilenbearbeitung unterstützt, können Karten je nach konfigurierten Möglichkeiten Inline- oder Formularbearbeitung, Löschen und Einfügen per Formular anbieten. Eine Inline-Entwurfszeile zum Einfügen gibt es bei Karten nicht.

## Bearbeitung und Feldkonfiguration

Wenn Quelle und Rechte CRUD erlauben, Edit cards als Off, Inline oder Form, Insert cards als Off oder Form und Allow delete konfigurieren. Cards haben keine Inline-Einfügezeile. Sichtbarkeit und Reihenfolge der Inhaltsfelder getrennt von reservierten Titel-/Untertitelfeldern wählen; dieselben Text-, Zahlen-, Datums-, Enum- und Atlassian-Feldtypen wie in Tabellen verwenden.
