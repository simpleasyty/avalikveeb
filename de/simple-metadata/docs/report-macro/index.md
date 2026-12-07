---
url: https://simpleasyty.com/de/simple-metadata/docs/report-macro/
language: de
---

BERICHTE ERSTELLEN

# Metadata Report erstellen

Erstellen Sie Confluence-Berichte mit Metadaten, Seitenstatus, Verantwortlichen, Mitwirkenden, Labels, Datumsangaben und Version.

## Spalten konfigurieren

Fügen Sie Metadata Report ein, wählen Sie ein berechtigtes Schema und die anzuzeigenden Felder. Der Bericht bereitet Seiten-, Bereichs- und Entity-Werte für lesbare Tabellenzellen auf.

## Feste und sichtbare Filter

Feste Filter begrenzen die Berichtskonfiguration. Sichtbare Filter erlauben Betrachter:innen eine Verfeinerung mit typisierten Steuerelementen; verfügbar sind nur indexierte Schemafelder.

## Steuerelemente und Formatierung wählen

Aktivieren Sie Suche und Filter, Sortierung, Gruppierung, Vollbild oder CSV-Download für den veröffentlichten Bericht. Wählen Sie komfortable oder kompakte Dichte und legen Sie Farben für Kopfzeile, Zeilen, Rahmen und Gruppenzeilen passend zur Seite fest.

## Ergebnisse laden

Berichte laden Metadaten schrittweise. Eine Berichtsabfrage kann bis zu 500 Metadatensätze zurückgeben; nutzen Sie gezielte indexierte Filter, damit große Ergebnismengen nutzbar bleiben.

## Nach einem vorübergehenden Confluence-Fehler fortfahren

Simple Metadata wiederholt bestimmte vorübergehend fehlgeschlagene Confluence-Abfragen beim Laden von Seiten und Prüfen des Zugriffs begrenzt. Bleibt Confluence nicht erreichbar, erklärt die App, dass Confluence die Anfrage nicht abschließen konnte, statt dies als fehlende Berechtigung darzustellen.

Verwenden Sie Try again (Erneut versuchen), wenn die Schaltfläche in der Verwaltung oder beim ersten Laden eines Makros erscheint. Kann ein bereits geladener Bericht seine Zeilen nicht abrufen, wählen Sie Refresh report (Bericht aktualisieren). Vor der Anzeige geschützter Inhalte wird der Zugriff erneut geprüft. Speichervorgänge werden nicht automatisch wiederholt. Prüfen Sie vor einem erneuten Speichern, ob Ihre Änderungen bereits übernommen wurden.

## Confluence-Systemfelder hinzufügen

Bearbeiten Sie das Metadata Report-Makro und öffnen Sie Add columns im Spalteneditor. Wählen Sie unter System fields die benötigten Seiteninformationen, fügen Sie die Spalten hinzu, prüfen Sie die Vorschau und speichern Sie das Makro. Veröffentlichen Sie die Seite, um die Änderung zu übernehmen. Bestehende Berichte behalten ihre gespeicherten Spalten, bis Sie weitere hinzufügen.

Der Katalog umfasst Seitenstatus, Seitenverantwortliche, Erstellungsdatum, Mitwirkende und Labels sowie Seitenersteller, letzte Bearbeiter, letzte Seitenänderung, Lebenszyklus und Version. Zusammen mit den fünf bisherigen Spalten stehen fünfzehn Systemfelder bereit. Diese Confluence-Informationen sind schreibgeschützt und benötigen keine zusätzlichen Schemafelder.

## Seitenverantwortung und Mitwirkende

Diese Personenspalten beschreiben unterschiedliche Rollen. Ein Wechsel der Seitenverantwortung ändert weder den ursprünglichen Ersteller noch die Autoren der Seitenversionen.

- Seitenverantwortliche (Page owner): die aktuell für die Seite verantwortliche Person.

- Seitenersteller (Page creator): die Person, die die Seite ursprünglich erstellt hat.

- Letzte Bearbeiter (Last editor): die Person, die die neueste Confluence-Seitenversion veröffentlicht hat.

- Mitwirkende (Contributors): unterschiedliche Autoren der abgerufenen Seitenversionen, nicht bloße Leser oder Kommentierende. Bei langen Versionsverläufen können ältere Mitwirkende fehlen, da der Abruf begrenzt ist.

## Redaktioneller Status, Lebenszyklus und Labels

Seitenstatus und Lebenszyklus beantworten unterschiedliche Fragen: Ein redaktioneller Zustand wie In Bearbeitung ist unabhängig davon, ob die Seite aktuell oder archiviert ist.

- Seitenstatus (Page status): der redaktionelle Inhaltsstatus mit seiner Confluence-Farbe. Ohne gesetzten Status erscheint ein Gedankenstrich.

- Lebenszyklus (Lifecycle): der Veröffentlichungszustand, etwa aktuell oder archiviert.

- Labels (Labels): die Seitenlabels als schreibgeschützte Markierungen.

## Datumsangaben und Version

Das Speichern von Metadaten und das Bearbeiten von Confluence-Seiteninhalten sind getrennte Vorgänge. Wählen Sie den Zeitstempel, der zu Ihrem Bericht passt.

- Erstellungsdatum (Date created): wann die Confluence-Seite erstellt wurde.

- Letzte Seitenänderung (Last page modified): der Zeitstempel der neuesten Confluence-Seitenversion.

- Zuletzt geändert (Last modified): wann das Metadatendokument gespeichert wurde. Diese bisherige Spalte zeigt nicht das Änderungsdatum der Seite.

- Version (Version): die neueste Versionsnummer der Confluence-Seite.

## Die Quellseite identifizieren

Die bisherigen Seiten- und Bereichsspalten stehen neben den neuen Feldern weiterhin zur Verfügung.

- Seitentitel (Page title): der Titel der Quellseite.

- Bereich (Space): der Name des Quellbereichs.

- Seiten-ID (Page ID): die Kennung der Quellseite.

- Bereichs-ID (Space ID): die Kennung des Quellbereichs.

## Verfügbarkeit der Seiteninformationen und Filter

Angemeldete Berichtsansichten und Einstellungsvorschauen rufen aktuelle Confluence-Informationen für aktivierte Spalten mit den Berechtigungen der betrachtenden Person ab. Laden Sie den Bericht neu, um spätere Seitenänderungen zu sehen. Fehlende oder nicht verfügbare Informationen erscheinen als Gedankenstrich. Ein fehlgeschlagener Abruf beweist nicht, dass eine Seite keine Labels oder Mitwirkenden hat.

Diese Spalten erzeugen keine indexierten Schemafelder. Feste und freigegebene Metadatenfilter verwenden weiterhin indexierte Schemafelder. Um Quellseiten nach Bereich oder Label auszuwählen, verwenden Sie Pages included in this report auf der Registerkarte Schema.

Für anonyme Leser und Gäste bleibt der bisherige öffentliche Zugriff bestehen: Berichte liefern aktivierte Metadatenspalten ohne diese für angemeldete Personen abgerufenen Confluence-Informationen. Der Bericht gewährt keinen Zugriff auf private Quellseiten.

## Gut lesbare importierte Statuswerte

Aus Confluence Page Properties importierte Statuswerte verwenden in Metadata Reports die Confluence-Palette, darunter Grün, Gelb, Blau und Rot. Die Zuordnung gilt auch für bestehende Schemata mit gespeicherten nativen Farbnamen. Ausdrücklich konfigurierte Hex-Farben bleiben unverändert, und Beschriftungen bleiben auf hellen und gelben Hintergründen gut lesbar.

## Einen Bericht für anonyme Leser:innen veröffentlichen

Die Berichtsseite und jede Quellseite müssen in Confluence bereits anonym lesbar sein. Der öffentliche Bericht behält den gespeicherten Seitenumfang und feste Filter bei, schließt private Quellseiten aus und liefert nur aktivierte Datenspalten. Eine öffentliche Berichtsseite veröffentlicht keine privaten Quellen.

Leser:innen können Suche, Sortierung, Gruppierung, freigegebene Filter, Vollbild und CSV nutzen, sofern sie im veröffentlichten Bericht aktiviert sind. Die Funktionen gelten für geladene Zeilen; Load more lädt weitere Ergebnisse. Ask Rovo steht in der öffentlichen Ansicht nicht bereit. Gäste verwenden denselben öffentlichen Zugriff und benötigen anonym lesbare Seiten.

## Spalten anordnen und formatieren

Im Spalteneditor des Berichts können Sie Spalten durch Ziehen neu anordnen, Überschriften umbenennen und Spalten deaktivieren, die Leser:innen nicht sehen sollen. Ergänzen Sie bei Bedarf Schemafelder oder Seitenkontext.

Öffnen Sie eine Spalte, um Texteffekte, Ausrichtung, Schreibrichtung, Breite und optionale Farben für Kopfzeile oder Zellen festzulegen. Für den gesamten Bericht stehen außerdem komfortable oder kompakte Dichte sowie Farben für Kopfzeilen, abwechselnde Zeilen, Rahmen und Gruppen zur Verfügung.

## Mit Rovo analysieren

Wenn Rovo auf Ihrer Site verfügbar ist, aktivieren Sie Ask Rovo (AI analysis) in den Anzeigeeinstellungen des Berichts. Speichern Sie das Makro und öffnen Sie die veröffentlichte Seite. Über Ask Rovo können Sie Fragen zum Bericht stellen. Die Analyse verwendet aktivierte Spalten und die aktuell gefilterten, geladenen Zeilen; große Berichte können gekürzt werden.

## Weitere Ergebnisse laden

Mit Load more laden Sie weitere Ergebnisse. Suche, Sortierung, Gruppierung, CSV-Export und Rovo-Analyse beziehen sich auf die geladenen Zeilen.

## Berichtsform aufbauen

Wählen Sie ein berechtigtes Schema und fügen Sie die benötigten Schemafelder sowie Systemkontext hinzu. Seitentitel, Bereich und letzte Änderung helfen beim Auffinden der Quelle; Spalten können aktiviert, umbenannt, geordnet und formatiert werden.

Das Makro zeigt gespeicherte Metadaten für sein Schema siteweit. Interaktionen verfeinern nur die Leseransicht und ändern weder Schema noch Quelldokumente.

## Steuerelemente konfigurieren

Aktivieren Sie Filterleiste, Sortierung und bei Bedarf Gruppierung. Vollbild schafft Platz für breite Berichte; CSV exportiert die nach aktiver Suche oder Filtern angezeigten Zeilen.

Feste Filter begrenzen den veröffentlichten Bericht. Sichtbare typisierte Filter basieren auf indexierten Feldern; konfigurieren Sie die Indizierung, bevor ein Prüfprozess davon abhängt.

## Dichte Daten lesbar machen

Wählen Sie komfortable oder kompakte Dichte und eine zurückhaltende Palette für Kopfzeilen, ungerade und alternierende Zeilen, Rahmen und Gruppenzeilen. Halten Sie Spalten und Filter fokussiert, da eine Anfrage höchstens 500 Metadatensätze liefert.
