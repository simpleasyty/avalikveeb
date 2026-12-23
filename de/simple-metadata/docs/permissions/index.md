---
url: https://simpleasyty.com/de/simple-metadata/docs/permissions/
language: de
---

SCHEMATA VERWALTEN

# Schema-Berechtigungen

Steuern Sie, wo Schemata verwendet werden können und wer sie ausfüllen darf.

## Eignung

Ein Schema kann nach Confluence-Bereichen, Seitenlabels und Gruppen eingeschränkt werden. Das Erfassungs- und Berichtsmakro bietet nur Schemata an, die für die Host-Seite und die aktuelle Person berechtigt sind.

## Zugriff vor der Veröffentlichung planen

Verwenden Sie den Schema-Berechtigungseditor, damit sensible Schemata nicht in unabhängigen Bereichen erscheinen. Testen Sie das Makro vor einem breiten Rollout mit einer vorgesehenen Autorin oder einem vorgesehenen Autor.

## Nach einem vorübergehenden Confluence-Fehler fortfahren

Simple Metadata wiederholt bestimmte vorübergehend fehlgeschlagene Confluence-Abfragen beim Laden von Seiten und Prüfen des Zugriffs begrenzt. Bleibt Confluence nicht erreichbar, erklärt die App, dass Confluence die Anfrage nicht abschließen konnte, statt dies als fehlende Berechtigung darzustellen.

Verwenden Sie Try again (Erneut versuchen), wenn die Schaltfläche in der Verwaltung oder beim ersten Laden eines Makros erscheint. Kann ein bereits geladener Bericht seine Zeilen nicht abrufen, wählen Sie Refresh report (Bericht aktualisieren). Vor der Anzeige geschützter Inhalte wird der Zugriff erneut geprüft. Speichervorgänge werden nicht automatisch wiederholt. Prüfen Sie vor einem erneuten Speichern, ob Ihre Änderungen bereits übernommen wurden.

## Öffentliche Seiten und Schemabeschränkungen

Die öffentliche Makroansicht aktiviert keinen anonymen Zugriff für eine Confluence-Site oder einen Bereich. Richten Sie öffentlichen Zugriff zuerst in Confluence ein und veröffentlichen Sie dann die Makrokonfiguration. Bei jeder Anfrage wird geprüft, ob die Host-Seite und die Quellseiten des Berichts öffentlich lesbar sind.

Bereichs- und Seitenlabelbeschränkungen des Schemas gelten weiterhin. Anonyme Leser:innen und Gäste erfüllen beim öffentlichen Zugriff keine Gruppenbeschränkungen des Schemas. Öffentliche Leser:innen erhalten keinen Zugriff auf Schemasuche, Verwaltung, Schreibaktionen oder aufbewahrten Verlauf. Prüfen Sie die veröffentlichte Seite vor dem Teilen ohne Anmeldung.

## Wie Eignung geprüft wird

Ein Schema kann nach Confluence-Bereich, Seitenlabel und Gruppenmitgliedschaft eingeschränkt werden. Die Einstellungen für Erfassung und Bericht fragen nur Schemata ab, die für Host-Seite und aktuelle Person berechtigt sind.

Kombinieren Sie Regeln als Schutzmaßnahmen: Wählen Sie den kleinsten passenden Umfang und testen Sie vor breiter Veröffentlichung mit der vorgesehenen Seite und Person.

## Verschobene Seiten planen

Die Eignung hängt vom aktuellen Seitenkontext ab. Ändert eine Seite Bereich oder Labels, prüfen Sie erneut, ob das Schema dort verfügbar sein und der Bericht die Metadaten weiterhin enthalten soll.
