---
url: https://simpleasyty.com/de/simple-metadata/docs/troubleshooting/
language: de
---

ADMINISTRATION & FEHLERBEHEBUNG

# Schemata, Filter und Berichte beheben

Prüfen Sie die häufigsten Probleme bei Berechtigungen, Indexierung und Berichtergebnissen.

## Vorbereitung

Prüfen Sie diese Voraussetzungen, bevor Sie den Schritten folgen.

- Das Schema, die Seite und der Bericht, die Sie prüfen.

## Schema fehlt

Vergleichen Sie Bereichs-, Seitenlabel- und Gruppenberechtigungen mit der Host-Seite und der aktuellen Person.

## Filter fehlt oder ist leer

Prüfen Sie, ob das Feld indexiert ist. Vor der Indexierung gespeicherte Metadaten müssen eventuell erneut gespeichert oder abgeglichen werden.

## Bericht ist unvollständig

Eine Listen- oder Berichtsabfrage liefert bis zu 500 Metadatensätze. Grenzen Sie die Ergebnisse mit indexierten Filtern ein.

## Confluence ist vorübergehend nicht verfügbar

Diese Meldung bedeutet, dass eine Confluence-API die Anfrage auch nach begrenzten automatischen Wiederholungen nicht abschließen konnte. Davon können Makros und die Verwaltungsansichten der App betroffen sein, obwohl die übrige Confluence-Seite geladen wird. Die Meldung allein bestätigt keine allgemeine Atlassian-Störung.

Warten Sie kurz und wählen Sie Try again (Erneut versuchen) in der App oder beim ersten Laden des Makros. Bei einer fehlgeschlagenen Zeilenabfrage in einem bereits geladenen Bericht verwenden Sie Refresh report (Bericht aktualisieren). Besteht das Problem weiterhin, senden Sie dem Support die Site-URL, die genaue Meldung und den ungefähren Zeitpunkt einschließlich Zeitzone.

Eine tatsächliche Berechtigungsverweigerung verhindert den Zugriff weiterhin. Die Wiederholung einer Leseabfrage gewährt keine Berechtigungen und wiederholt keinen Speichervorgang. Bei einer länger andauernden Confluence-Störung können Metadaten weiterhin nicht geladen werden.

## Ein Gast kann die Seite öffnen, aber nicht ihre Metadaten sehen

Confluence-Gäste sind angemeldet und können Zugriff auf private Seiten haben. Simple Metadata verwendet für Gäste derzeit den öffentlichen, schreibgeschützten Zugriff. Der Gastzugriff auf Metadaten privater Seiten wird daher nicht unterstützt. Das Makro erklärt diese Einschränkung jetzt ausdrücklich.

Die Meldung bedeutet nicht, dass die Gasteinladung fehlgeschlagen ist, und ändert die Confluence-Seitenberechtigungen nicht. Für die bestehende öffentliche Ansicht müssen die Host-Seite und jede Berichtsquellseite anonym lesbar sein. Die anwendbaren Schemabeschränkungen gelten weiterhin.
