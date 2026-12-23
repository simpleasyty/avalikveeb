---
url: https://simpleasyty.com/de/changelog/whats-new/
language: de
---

ÄNDERUNGSPROTOKOLL

# Was gibt’s Neues?

Produktneuigkeiten, Verbesserungen und Fehlerbehebungen für Simple Tables, Simple Metadata und Simple DB.

## 2026

48 von 48 Aktualisierungen

### Version 5.1.0

Simple DBNeueste Version

Veröffentlicht am 23. Dezember 2026

Simple DB 5.1.0 korrigiert öffentliche Makros, die abgemeldet funktionierten, nach der Anmeldung aber einen Fehler zu fehlenden Quellrechten zeigten.

#### Öffentliche Ergebnisse lesbar halten

- Fehlt einem angemeldeten Besucher Read auf der Quelle, kann ein ausdrücklich freigegebenes Makro dasselbe autorisierte öffentliche Ergebnis schreibgeschützt anzeigen.

- Besucher mit Read behalten ihre normalen Quellergebnisse und bestehenden Rechte. Private Seiten, deaktiviertes öffentliches Lesen und entzogene Autorenrechte blockieren öffentliche Ergebnisse weiterhin.

- Die Korrektur gilt für Blockmakros und Inline-Werte. Sie erteilt keine Rechte auf Quelltabellen, verändert keine Editorentwürfe und ersetzt fehlgeschlagene Schreibvorgänge nicht durch öffentliche Abfragen.

### Version 5.0.0

Simple DB

Veröffentlicht am 22. Dezember 2026

Simple DB 5.0.0 ergänzt anonymes Lesen von Ergebnissen auf öffentlichen Confluence-Seiten.

#### Ein schreibgeschütztes Ergebnis veröffentlichen

- Allow anonymous reading on public pages im Makro Simple DB oder Simple DB value aktivieren, das Makro speichern und die Seite veröffentlichen. Site, Bereich und Seite müssen anonymen Zugriff bereits erlauben.

- Tabellen, Diagramme, Karten, Metrics-/KPI-Übersichten oder Inline-Werte über eine ausdrücklich autorisierte SELECT-Abfrage mit festen Parametern und bis zu 5.000 Ergebniszeilen teilen.

- Das vollständig ausgewählte Ergebnis ist öffentlich, einschließlich ausgeblendeter Spalten. Nur Daten auswählen, die veröffentlicht werden dürfen.

#### Das App-Update prüfen

- Diese Hauptversion ergänzt read:content.permission:confluence zur Prüfung von Seitenrechten. Die Administration sollte beim Update angeforderte Berechtigungen prüfen. Vorhandene Makros bleiben bis zur ausdrücklichen Freigabe privat.

### Version 4.6.0

Simple DB

Veröffentlicht am 16. Dezember 2026

Simple DB 4.6.0 bietet Tabellen- und Kartenansichten dieselbe konfigurierbare Such- und Filterleiste.

#### Bedienelemente für Leser wählen

- Unter Display statt eines einzelnen Ein-/Aus-Schalters Search & filter, Search only, Filter only oder Hidden wählen.

- Wenn beide Modi verfügbar sind, den Startmodus und dessen Such- oder Filterbedingungen in der Vorschau festlegen. Gespeicherte Filter können aktiv bleiben, während die Leiste für Leser ausgeblendet ist.

#### Strukturierte Filter für Karten

- Karten mit typisierten Bedingungen, UND/ODER-Gruppen und relativen Datumswerten über dieselben Bedienelemente wie Tabellen filtern.

- Geladene Ergebniszeilen über alle Seiten durchsuchen und filtern. Änderungen von Lesern bleiben im veröffentlichten Makro lokal. Für andere Datenbankzeilen SQL oder Parameter ändern.

### Version 4.5.0

Simple DB

Veröffentlicht am 15. Dezember 2026

Simple DB 4.5.0 veröffentlicht Metrics-/KPI-Ansichten für SQL-Leseergebnisse in Studio und im Makro Simple DB.

#### KPI-Übersichten erstellen

- Ausgewählte numerische Spalten der ersten Zeile verwenden oder je Ergebniszeile eine Kachel mit Beschriftungs-, Wert- und optionaler Zielspalte erzeugen.

- Titel, Beschreibungen, Ziele, Vergleiche und Zahlenformate festlegen. Ziele als Zahlen, Fortschrittsbalken oder Messanzeigen mit Higher is better oder Lower is better darstellen.

- Große Werte mit Humanized abkürzen und eine bis fünf Kacheln je Zeile mit Comfortable oder Compact anordnen.

#### Speichern und teilen

- Ohne gesonderten Funktionsschalter eine Metrics-Ergebnisansicht erstellen, an der Quelle speichern und auf einer Confluence-Seite wiederverwenden.

- Metrics ist schreibgeschützt und zeigt höchstens 48 Kacheln. Daten für Zusammenfassungen zuvor in SQL aggregieren.

### Version 4.4.0

Simple DB

Veröffentlicht am 15. Dezember 2026

Simple DB 4.4.0 ist ein Update der Nebenversion.

### Version 4.3.0

Simple DB

Veröffentlicht am 14. Dezember 2026

Simple DB 4.3.0 ergänzt die Vorlage Codegeist 2026 — Project Horizon und verbessert die Vorlageninstallation sowie SQL Studio.

#### Vorlagen und Studio

- Das neue Project-Horizon-Beispiel verknüpft Daten, Nachweise und Freigaben für eine Prüfung vor dem Start.

- Empfohlene Ansichten bleiben beim Installieren von Vorlagentabellen und SQL-Views erhalten. Studio wendet beim Öffnen eines Objekts eine verfügbare Empfehlung an, sofern sie keine Tabellenansicht ist. Neu geöffnete gespeicherte Abfragen werden automatisch ausgeführt.

#### SQL-Korrekturen

- Beim Anwenden eines Namenspräfixes für Vorlagen bleiben SQL-Zeichenfolgenliterale, Kommentare und benannte Parameter unverändert.

### Version 4.2.0

Simple DB

Veröffentlicht am 14. Dezember 2026

Simple DB 4.2.0 führt Suggested Charts und einen neuen Diagrammeditor ein, um SQL-Ergebnisse zu erkunden und wiederverwendbare Ansichten zu teilen.

#### Suggested Charts

- Ideen aus den Spalten mit Live-Miniaturen und Begründung entdecken: Trends, Kategorieaufteilungen, Rangfolgen, Datensatzanzahlen und Beziehungen zwischen Zahlen.

- Vollständige Vorschläge für Datenvorbereitung und Diagramm nutzen oder Darstellungen einer bestehenden Zusammenfassung vergleichen. Alternativen zu einem angepassten Diagramm vor Use this testen; Filter und kompatible Stile bleiben erhalten.

#### Ein gemeinsamer Diagrammbereich

- Gruppen, Datumsperioden, Zahlenbereiche, Berechnungen, Filter, Sortierung und Top N unter Data anpassen. Zusammenfassung und beitragende Zeilen in der Vorschautabelle prüfen.

- Zehn Darstellungen wählen, darunter gruppierte, gestapelte und 100%-Balken, Linien, Flächen, Streu-, Kreis- und Ringdiagramme. Achsen, Serien, Ringe, Beschriftungen, Farben und Zahlenformate mit Undo und ausdrücklicher Reparatur fehlender Spalten konfigurieren.

- Chart-Ansichten für Leseergebnisse ohne gesonderten Charts-Funktionsschalter erstellen, an Quellobjekten speichern und über das Simple DB-Makro wiederverwenden. Vorlagen verwenden die neue Diagrammkonfiguration.

#### Studio-Verbesserungen

- Ergebnis-Tabs behalten beim Speichern oder Entfernen gespeicherter Versionen ihre Reihenfolge. Entwürfe und ungespeicherte Änderungen sind erkennbar; ein Doppelklick auf den Ansichts-Tab öffnet die Einstellungen.

- Wiederholte automatische Abfragestarts während einer laufenden Ausführung verhindern.

### Version 4.1.0

Simple DB

Veröffentlicht am 12. Dezember 2026

Simple DB ergänzt öffentliche Confluence-Ergebnisse, SQL-Importe im Hintergrund und klarere Rückmeldungen bei der Arbeit mit Daten.

#### Öffentliche Confluence-Makros

- Anonymes Lesen für die Makros Simple DB und Simple DB value auf öffentlichen Confluence-Seiten ausdrücklich aktivieren. Öffentliche Ergebnisse unterstützen SELECT-Abfragen mit festen Parametern. Der Seitenzugriff sowie die App- und Quellberechtigungen des veröffentlichenden Autors werden erneut geprüft.

- Öffentliche Zeilen und Spalten in SQL auswählen. In der Darstellung ausgeblendete Spalten bleiben Teil des öffentlichen Ergebnisses.

#### SQL-Ausführung und Importe

- SQL-Schreibvorgänge zeigen eine Erfolgsbestätigung, die Anzahl betroffener Zeilen und die Ausführungszeit. Die Registerkarte Data der Tabelle öffnen oder SELECT ausführen, um die Zeilen anzusehen.

- Große SQL-Dateien mit Fortschrittsanzeige vorbereiten und hochladen; anschließend die Hintergrundausführung und Fehlerdetails unter Processes verfolgen. Vorbereitung und Upload lassen sich abbrechen, bevor der Import in die Warteschlange aufgenommen wird.

- Importe stoppen beim ersten SQL-Fehler. Frühere Anweisungen bleiben festgeschrieben.

#### Filter und Darstellung

- Bestehende Filterbedingungen bearbeiten, gefilterte Spalten an den Tabellenüberschriften erkennen und Auswahlfelder ohne abgeschnittene Menüs verwenden. Das Filtern geladener Makroergebnisse lädt nicht mehr das gesamte Makro neu.

- Kompaktere Zeilenformulare, einheitliche Enum-Farben mit Optionen aus geladenen Werten, deutlichere Kennzeichnungen ausgeblendeter Spalten und gekürzte Vorschauen sowie einfachere Hinweise auf fehlende Quellen.

### Version 3.4.0

Simple DB

Veröffentlicht am 23. November 2026

Simple DB 3.4.0 erleichtert die Konfiguration und Nutzung von Studio und Seitenmakros.

#### Suche und Filter

- Geladene Tabellenergebnisse mit typisierten Bedingungen, UND/ODER-Gruppen und relativen Datumswerten filtern. Standardfilter speichern und die Filterleiste bei Bedarf für Leser ausblenden.

- Geladene Kartenergebnisse durchsuchen; Seitennummerierung und Bearbeitung bleiben den richtigen Datensätzen zugeordnet.

#### Ansichten und Makrokonfiguration

- Benutzerdefinierte Quellansichten im Makroeditor erstellen, aktualisieren und löschen, mit Schreibrechteprüfung und Bestätigung vor dem Löschen.

- Zuerst eine Quelle wählen, dann ihre Ansicht in einem übersichtlicheren zweistufigen Arbeitsbereich konfigurieren. Aktuelle Quelle und handlungsorientierte Fehlerhinweise an einer Stelle sehen.

#### Studio und Vorlagen

- Verbesserte Lade-, Verfügbarkeits- und Berechtigungszustände, Navigation, Feldbeschriftungen und Tooltips.

- Übersichtlichere Vorlagenvorschauen und enthaltene Ansichten sowie einheitliche Steuerelemente für gespeicherte Ansichten.

### Version 3.3.0

Simple DB

Veröffentlicht am 23. November 2026

Erforderliche Berechtigungen geändert. Hinzugefügt: read:page:confluence, write:page:confluence, read:space:confluence, read:chat:rovo.

### Version 9.12.0

Simple TablesNeueste Version

Veröffentlicht am 18. November 2026

#### Tour & Skills kennenlernen

Finden Sie Funktionen mit kurzen Anleitungen im Editor und behalten Sie Ihre persönlichen Entdeckungen über Tabellen hinweg.

#### Mit Beispieldaten ausprobieren

Neue Nutzer können eine fertige Tabelle erkunden, bevor sie eigene Daten verbinden. Setzen Sie eine unvollständige Tour fort oder starten Sie sie in Skills erneut.

### Version 3.9.0

Simple MetadataNeueste Version

Veröffentlicht am 6. November 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 9.11.0

Simple Tables

Veröffentlicht am 3. November 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 3.8.0

Simple Metadata

Veröffentlicht am 3. November 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 2.1.0

Simple DB

Veröffentlicht am 2. November 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 9.10.0

Simple Tables

Veröffentlicht am 30. Oktober 2026

#### Zuverlässigere Prüfung vor der Umwandlung

Falsche Hinweise auf unveröffentlichte Änderungen werden behoben, wenn Confluence nur Informationen zur Standardformatierung ergänzt. Tatsächliche Änderungen an Seite oder Entwurf erfordern weiterhin eine erneute Prüfung. Kann eine Prüfung nicht abgeschlossen werden, erklärt der Migrationsbereich das Prüfproblem, statt ausstehende Änderungen zu melden.

#### Bei langsamen Confluence-Antworten fortfahren

Die Umwandlung verarbeitet vorübergehende Lesefehler und fehlende Speicherantworten zuverlässiger. Das veröffentlichte Ergebnis wird geprüft, ohne die Veröffentlichung automatisch zu wiederholen. Bleibt das Ergebnis unbestätigt, folgen Sie den Hinweisen zur Prüfung und zum Neuladen der Seite. Native Tabellen können bereits geprüft werden, während geeignete Page Properties Reports noch überprüft werden.

#### Native Überschriften und ursprüngliche Werte erhalten

Überschriften wie =1+1 oder A[0] bleiben Text. Wiederholte Überschriften behalten unabhängige Spaltenwerte in Vorschauen, Berechnungen, Verknüpfungen und Exporten. Gemischte Werte, Codes mit führenden Nullen, lange Kennungen und Zahlen mit drohendem Präzisionsverlust behalten ihren ursprünglichen Text. Unterschiedliche Währungen oder Prozentformate werden nicht in ein gemeinsames Zahlenformat gezwungen. Unterschiedliche Textformatierungen sowie Absatz- und Listengrenzen bleiben besser erhalten.

### Version 3.7.0

Simple Metadata

Veröffentlicht am 30. Oktober 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 3.6.0

Simple Metadata

Veröffentlicht am 27. Oktober 2026

#### Vorübergehende Confluence-Fehler abfangen

Simple Metadata wiederholt vorübergehend fehlgeschlagene Confluence-Abfragen beim Laden von Seiten und Prüfen des Zugriffs. Bleibt Confluence nicht erreichbar, zeigen Verwaltung und Makros eine verständliche Meldung mit einer Möglichkeit, die Leseabfrage erneut zu versuchen. Bereits geladene Berichte können über Refresh report (Bericht aktualisieren) fortgesetzt werden. Vor der Anzeige geschützter Metadaten wird der Zugriff erneut geprüft; Speichervorgänge werden nicht automatisch wiederholt.

#### Klarere Hinweise für Confluence-Gäste

Gäste auf privaten Seiten erhalten jetzt eine Erklärung, dass Simple Metadata die Makroansicht für Gäste derzeit nur auf öffentlich zugänglichen Seiten unterstützt. Eine Gasteinladung allein ermöglicht keinen Metadatenzugriff auf private Seiten. Bestehende Seiten- und Schemabeschränkungen gelten weiterhin.

#### Zuverlässige Nutzungsanalyse

Behebt Fälle, in denen die Erfassung von Nutzungsereignissen in bestimmten Release-Builds deaktiviert war. Gäste und anonyme Leser:innen bleiben von der Analyse ausgeschlossen. Datenschutzeinstellungen des Browsers können die Übermittlung weiterhin verhindern.

### Version 9.9.0

Simple Tables

Veröffentlicht am 24. Oktober 2026

#### Mehr Farben im Atlassian-Raster

Wählen Sie aus 36 Hintergrundfarben in vier Reihen mit je neun Farben. Darunter steht Standard. Tabellen-, Spalten- und Enum-Hintergründe verwenden dieselbe Palette. Für Text gibt es eine eigene Palette mit zwei Reihen und der Option Weiß. Bereits gespeicherte Farben bleiben erhalten.

#### Lesbare Überschriften auf dunklen Hintergründen

Automatische Tabellen-Texte und Symbole in Überschriften passen sich für besseren Kontrast an den Hintergrund an. Sortier- und Gruppierungssymbole bleiben auch beim Darüberfahren und Bedienen lesbar. Aktive Filter erscheinen oben rechts in der jeweiligen Überschrift als Eckmarkierung in der Farbe ihrer Regel. Eine kontrastierende Trennlinie hält die Markierung auch auf ähnlichen Hintergrundfarben sichtbar. Aktive Sortierungen erhalten einen dezenten Hintergrundton mit integrierter Prioritätszahl. Ausdrücklich gewählte Textfarben und beibehaltene Confluence-Textformatierungen behalten ihre Farben.

#### Dezente Inkognito-Kennzeichnung

Eine kleine Eckmarkierung ersetzt das eingerahmte Inkognito-Symbol in der Spaltenüberschrift. Zeigen Sie mit der Maus darauf oder fokussieren Sie sie per Tastatur, um die Erklärung zur Sichtbarkeit nur für Seitenbearbeiter zu lesen.

### Version 3.5.0

Simple Metadata

Veröffentlicht am 24. Oktober 2026

#### Zehn weitere Confluence-Felder in Metadata Reports

Ergänzen Sie Ihre Berichte um Seitenstatus, Seitenverantwortliche, Erstellungsdatum, Mitwirkende und Labels sowie Seitenersteller, letzte Bearbeiter, letzte Seitenänderung, Lebenszyklus und Version. Zusammen mit Seitentitel, Bereich, Zuletzt geändert, Seiten-ID und Bereichs-ID stehen fünfzehn Systemfelder bereit.

#### Übersichtlichere Informationen für die Seitenverwaltung

Sehen Sie den redaktionellen Seitenstatus mit seiner Confluence-Farbe, unterscheiden Sie ihn vom aktuellen oder archivierten Lebenszyklus und erkennen Sie Verantwortliche, Ersteller und letzte Bearbeiter getrennt. Mitwirkende zeigt unterschiedliche Autoren der abgerufenen Seitenversionen; bei langen Verläufen können ältere Autoren fehlen. Letzte Seitenänderung zeigt den Zeitstempel der Confluence-Seitenversion. Die bisherige Spalte Zuletzt geändert zeigt weiterhin, wann die Metadaten gespeichert wurden.

#### Die benötigten Spalten auswählen

Bearbeiten Sie Metadata Report und öffnen Sie Add columns → System fields. Bestehende Berichte behalten ihre Spalten, Reihenfolge und Formatierung, bis Sie sie ändern. Aktuelle Confluence-Informationen werden in angemeldeten Ansichten für aktivierte Spalten mit den Berechtigungen der betrachtenden Person abgerufen. Für anonyme Leser und Gäste bleibt das bisherige Verhalten mit öffentlich zugänglichen Metadatenspalten bestehen.

### Version 9.8.0

Simple Tables

Veröffentlicht am 21. Oktober 2026

#### Spaltentypen auf einen Blick erkennen

Kleine Symbole in den Überschriften kennzeichnen Text-, Zahlen-, Datums-, Boolean- und Enum-Spalten. Bei neuen Tabellen sind sie standardmäßig aktiviert und lassen sich unter Anzeige → Symbole für Spaltentypen anzeigen ein- oder ausschalten. Bestehende Tabellen behalten ihre gespeicherte Einstellung.

#### Gruppierungsebenen leichter verfolgen

Die Gruppierung hat ein eigenes Symbol neben der Sortierung. Aktive Gruppen zeigen ihre Reihenfolge. Passende blaue, violette, türkise und bernsteinfarbene Akzente verbinden die Symbole mit dezent eingefärbten Gruppenzeilen. Die Farben passen sich an den hellen und dunklen Modus an und berücksichtigen eigene Tabellenfarben.

#### Frisches Aussehen für Umwandlungsvorschläge

Der vertraute Umwandlungshinweis erhält einen sanften violett-rosa-gelben Farbverlauf. Aufbau, Umwandlungsvorschau und Einstellungen für Vorschläge bleiben vertraut.

### Version 9.7.0

Simple Tables

Veröffentlicht am 20. Oktober 2026

#### Vor der Umwandlung vergleichen

Öffnen Sie über den Seitenhinweis einen großzügigen Migrationsbereich. Vergleichen Sie Aktuelle Daten mit der interaktiven Vorschau von Simple Tables, prüfen Sie jede Tabelle oder jeden Bericht und wandeln Sie ein Element oder alle geeigneten Elemente gemeinsam um. Die Schaltfläche nennt die Inhalte, die veröffentlicht werden.

#### Mehr aus Ihren Spalten ablesen

Native Tabellen und Page Properties Reports können wiederkehrende Texte als farbige Kategorien, explizite Prozentwerte als Fortschrittsbalken sowie formatierte Zahlen und Währungen, Kalenderdaten und boolesche Anzeigen darstellen, wenn die Werte dazu passen. Die erkannten Einstellungen bleiben nach der Umwandlung erhalten; ursprüngliche Inhalte, native Formatierungen und Links in Berichtstiteln werden bewahrt.

#### Klarere Lade- und Veröffentlichungshinweise

Berichte werden auf Anfrage geladen. Eine animierte Ladeansicht zeigt den Scan-Fortschritt. Ausstehende Seitenänderungen pausieren Vorschauen und Umwandlung für alle Elemente, auch wenn nur eines geändert wurde. Veröffentlichen Sie im Confluence-Editor und prüfen und wählen Sie die aktualisierten Inhalte danach erneut aus. Die Prüfung ist zuverlässiger, wenn eine andere Tabelle auf der Seite bereits umgewandelt wurde. Lässt sich das gespeicherte Ergebnis nicht bestätigen, führt eine eigene Ansicht zum Neuladen und Prüfen der Seite und des Editors.

#### Das Ergebnis entdecken

Nach der Umwandlung sehen Sie die umgewandelten Tabellen und wechseln bei mehreren Elementen zwischen Tabs. Kontextbezogene Anleitungen und eine Live-Demo in Confluence zeigen Möglichkeiten für Suche, Filter, Gruppierung und Berechnungen. Diese Links öffnen sich in einem neuen Tab. Suche, Sortierung und Filter in der Vorschau bleiben lokal.

#### Vorschläge klar ausblenden

Die Banneraktion heißt jetzt Ausblenden. Wählen Sie, ob Sie Vorschläge auf dieser Seite für sich ausblenden oder die gezeigten Vorschlagsarten für sich auf der gesamten Website deaktivieren möchten. Bestehende Präferenzen bleiben erhalten.

### Version 3.4.0

Simple Metadata

Veröffentlicht am 19. Oktober 2026

#### Metadaten auf öffentlichen Confluence-Seiten

Besucher:innen können das Simple Metadata-Makro und Metadata Reports ohne Anmeldung lesen, wenn Confluence den anonymen Zugriff auf die Seiten bereits erlaubt. Erfassungsmakros zeigen aktuelle Metadaten ohne Bearbeitung, Reparatur oder Verlauf.

#### Berichte beachten Seitenberechtigungen

Öffentliche Berichte enthalten nur öffentlich lesbare Quellseiten und aktivierte Datenspalten. Gespeicherte Seitenfilter und feste Filter bleiben wirksam. Suche, Sortierung, Gruppierung, freigegebene Filter, Vollbild und CSV stehen bereit, wenn sie konfiguriert sind. Nur Editoren und Makro verbergen blenden Erfassungsmakros weiterhin aus. Gruppenbeschränkte Schemata bleiben gesperrt; öffentliche Leser:innen erhalten keinen Zugriff auf Verwaltung oder Ask Rovo.

#### Native Statusfarben in Berichten

Aus Confluence Page Properties importierte Statuswerte verwenden die Confluence-Palette, darunter Grün, Gelb, Blau und Rot. Das gilt auch für bestehende Schemata mit gespeicherten nativen Farbnamen; ausdrücklich konfigurierte Hex-Farben bleiben unverändert. Beschriftungen bleiben auf hellen und gelben Hintergründen gut lesbar.

#### Übersichtlichere Page Properties-Suche

Eine leere Berichtssuche zeigt eine übersichtliche illustrierte Ansicht mit Hinweisen zum gewählten Bereich und gemeinsamen Label. Neue Berichte werden möglicherweise noch von Confluence indexiert. Warten Sie einige Minuten und wählen Sie erneut Find content.

### Version 9.6.0

Simple Tables

Veröffentlicht am 16. Oktober 2026

#### Ausstehende Änderungen veröffentlichen, dann umwandeln

Enthält eine Seite unveröffentlichte Änderungen, prüfen Sie den zuletzt gespeicherten Entwurf und öffnen den Confluence-Editor im selben Tab. Veröffentlichen Sie dort die ausstehenden Inhalts- und Titeländerungen einschließlich der gespeicherten Änderungen anderer Personen. Prüfen Sie danach erneut, bevor Sie Tabellen oder Page Properties Reports umwandeln.

#### Die aktuellen Inhalte prüfen

Änderungen nach der Prüfung aktualisieren Vorschau und Auswahl vor einer erneuten Bestätigung. Wandeln Sie einen Inhalt oder alle geeigneten Inhalte gemeinsam um; ihre Positionen und der übrige Seiteninhalt bleiben erhalten. Dieser Ablauf gilt für veröffentlichte Seiten. Live Docs sind ausgeschlossen.

#### Ein klarer nächster Schritt bei ungewissem Ergebnis

Wenn sich die Veröffentlichung nicht bestätigen lässt, ersetzt Seite neu laden die Umwandlungsaktion. Prüfen Sie die Seite und danach den Editor vor einem weiteren Versuch. Simple Tables veröffentlicht die Umwandlung nicht automatisch ein zweites Mal.

#### Die Live-Demo entdecken

Öffnen Sie die Confluence-Demo direkt über Entdecken Sie Ihre Tabelle unter Erste Schritte und probieren Sie vorhandene Beispiele aus.

#### Vorschläge mit klarem Geltungsbereich

Hinweise für native Tabellen beginnen bei 21 Zeilen einschließlich Kopfzeile; kleinere Tabellen bleiben von Bannerprüfung und Sammelumwandlung ausgeschlossen. Hinweise für Page Properties Reports beginnen bei 10 Zeilen einschließlich Kopfzeile (neun Quellseiten); kleinere Berichte bleiben ebenfalls von Bannerprüfung und Sammelumwandlung ausgeschlossen. Klarere Texte passen sich an Tabellen, Berichte oder beides an. Mit Nicht hier blendest du Hinweise auf dieser Seite für dich aus oder deaktivierst die gezeigten Hinweisarten auf der Website. In den Präferenzen kannst du ausgeblendete Seiten wiederherstellen, ohne den normalen Zeitplan zurückzusetzen.

### Version 9.5.0

Simple Tables

Veröffentlicht am 15. Oktober 2026

#### Ein reibungsloserer Confluence-Workflow

Verwandeln Sie vorhandene Tabellen und Page Properties Reports in interaktive Ansichten und behalten Sie dabei die Inhalte Ihres Teams und die vertraute Seitenbearbeitung bei. Prüfen Sie die Änderungen vor dem Veröffentlichen und erhalten Sie anschließend klarere Bestätigungen.

#### Berichte auf einen Blick prüfen

Sehen Sie, wie viele Seiten und Spalten enthalten sind. Die Zahlen werden beim Laden des Berichts aktualisiert.

#### Informationen klar darstellen

Fett- und Kursivformatierung sowie Links bleiben an den ursprünglichen Textstellen innerhalb jeder Zelle erhalten, damit wichtige Details leicht erkennbar und lesbar bleiben.

#### Vorschläge nach Ihren Wünschen

Umwandlungsvorschläge werden seltener, wenn Sie keine Vorschau öffnen: bis zu fünf Anzeigen am ersten aktiven Tag, zwei am nächsten und dann eine. Danach folgen zwei wöchentliche Erinnerungen und anschließend eine alle 30 Tage. Bei Abwesenheit werden keine Stufen übersprungen. Heute nicht blendet Vorschläge für mindestens 24 Stunden vollständig aus, ohne einen Tab zu hinterlassen; längere geplante Wartezeiten bleiben bestehen. In Ihren Präferenzen können Sie Vorschläge deaktivieren.

### Version 9.4.0

Simple Tables

Veröffentlicht am 15. Oktober 2026

Neu erstellte Version des Vorschau-Updates: klarere Bestätigungen, laufende Seiten- und Spaltenzähler, erhaltene Inline-Formatierung und eine kontoweite Pause von 24 Stunden für Umwandlungsvorschläge.

### Version 9.3.0

Simple Tables

Veröffentlicht am 15. Oktober 2026

Klarere Umwandlungsvorschauen und Bestätigungen, laufende Seiten- und Spaltenzähler, erhaltene Inline-Formatierung und eine kontoweite Pause von 24 Stunden für Umwandlungsvorschläge.

### Version 9.2.0

Simple Tables

Veröffentlicht am 15. Oktober 2026

#### Page Properties Reports direkt auf der Seite umwandeln

Prüfen Sie geeignete native Page Properties Reports und wandeln Sie sie in Live-Makros Simple Table um. Jeder Bericht behält seinen Quellbereich, seine Labels und die unterstützten Eigenschaftsspalten. Berichte mit nicht übertragbaren Einstellungen bleiben nativ.

#### Mehrere Labels in einem Live-Bericht verwenden

Wählen Sie ein oder mehrere Page-Properties-Labels in einem Space. Seiten mit mindestens einem ausgewählten Label erscheinen nur einmal, auch wenn mehrere Labels passen. Bestehende Tabellen mit einem Label funktionieren weiterhin. Horizontale Eigenschaftstabellen mit einer Kopfzeile und einer Wertezeile werden korrekt gelesen.

#### Ein Hinweis für alle ausstehenden Umwandlungen

Native Tabellen und Page Properties Reports teilen sich einen Hinweis, auch bei mehreren Berichten auf derselben Seite. Prüfen und konvertieren Sie jeden Inhalt einzeln oder veröffentlichen Sie alle ausgewählten Ersetzungen gemeinsam in einer neuen Seitenversion. Bereits umgewandelte Makros lösen keine Vorschläge aus. Tabellen- und Berichtshinweise haben getrennte Site- und persönliche Optionen.

#### Zuverlässigere Prüfungen vor und nach der Umwandlung

Die Umwandlung prüft Seitenversionen, unveröffentlichte Änderungen und Quelldaten vor dem Veröffentlichen und kontrolliert danach die veröffentlichte Seite sowie den Editorentwurf. Nicht lesbare oder unvollständige Berichte werden nicht umgewandelt. Tabellen mit verbundenen Zellen, Bildern oder nicht unterstützten verschachtelten Inhalten werden nicht vorgeschlagen.

#### Klarere Datenschutzinformationen zu Produktanalysen

Unsere Datenschutzerklärung beschreibt pseudonymisierte Analysekennungen, Site- und Installationskontext, Administrationskontrollen und die Ereignisaufbewahrung von 36 Monaten. Tabellenwerte und Metadateneinträge werden nicht als Eigenschaften von Produktereignissen gesendet.

### Version 9.1.0

Simple Tables

Veröffentlicht am 12. Oktober 2026

#### Native Confluence-Tabellen direkt auf der Seite umwandeln

Personen mit Bearbeitungsrecht können auf einer veröffentlichten Seite mit nativen Tabellen einen Umwandlungshinweis prüfen. Sehen Sie sich Zeilen und Spalten in der Vorschau an und wandeln Sie eine oder alle nativen Tabellen der Seite um. Den Inhalt bearbeiten Sie anschließend im Makro Simple Table with Body weiter. Zeilen, Zellinhalte und native Formatierungen bleiben im Makro erhalten. Jede ausgewählte Tabelle wird an derselben Stelle ersetzt; Confluence veröffentlicht dafür eine neue Seitenversion.

#### Selbst entscheiden, wann Hinweise erscheinen

Nicht jetzt klappt den Hinweis auf dieser Seite ein; Migration anzeigen öffnet ihn wieder. Nie wieder vorschlagen blendet Hinweise für Ihr Konto aus. Unter Simple Tables → Deine Präferenzen können Sie sie wieder aktivieren. Confluence-Administratoren können die Hinweise unter Simple Tables → Simple Table-Einstellungen für die gesamte Site ausschalten.

#### Unveröffentlichte Seitenänderungen schützen

Wenn ein Entwurf unveröffentlichte Änderungen enthält oder sich die Tabelle vor der Umwandlung ändert, stoppt Simple Tables. Die ursprüngliche Tabelle bleibt erhalten. Ein alter Entwurf mit demselben Inhalt wie die veröffentlichte Seite verhindert die Umwandlung nicht.

### Version 9.0.0

Simple Tables

Veröffentlicht am 12. Oktober 2026

Erforderliche Berechtigungen geändert. Hinzugefügt: write:page:confluence.

### Version 8.7.0

Simple Tables

Veröffentlicht am 12. Oktober 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 8.6.0

Simple Tables

Veröffentlicht am 9. Oktober 2026

#### Flexiblere Pivot-Tabellen für Analysen

Fügen Sie mehrere Felder unter Rows, Columns und Values hinzu. Die Feldreihenfolge bestimmt die Zeilen- und Spaltenhierarchie; Columns kann leer bleiben. Für jeden Wert wählen Sie separat Count, Sum, Average, Max oder Min.

#### Summen und leere Spalten steuern

Aktivieren Sie Zeilen- und Spaltensummen unabhängig voneinander. Hide empty columns entfernt Pivot-Wertespalten nur, wenn alle Ergebnisse leer sind. Fehlende oder null-Zahlenwerte bleiben als leere Zellen sichtbar; Nullen werden angezeigt und mitberechnet.

#### Pivot und Quelldaten vergleichen

Wechseln Sie in den Einstellungen unten in der Vorschau zwischen Pivot table und Original table, ohne die gespeicherte Pivot-Konfiguration zu ändern. Die Pivot-Einstellungen sind kompakter und die Vorschau lässt sich unabhängig scrollen. Die Pivot-Ergebnisse bleiben beim Bearbeiten und Anzeigen der Seite konsistent.

#### Page-Properties-Quellbereich prüfen

Im Fußbereich der Vorschau in den Einstellungen stehen jetzt der gespeicherte Space und das Label einer Page-Properties-Tabelle. So lässt sich der Quellbereich leichter prüfen.

### Version 8.5.0

Simple Tables

Veröffentlicht am 5. Oktober 2026

#### Verknüpfte Tabellen mit sichtbarem Fortschritt laden

Große Joins werden jetzt in Schritten von 500 Zeilen angezeigt. Seitenansicht und Einstellungen zeigen den Ladefortschritt; in der Filterleiste steht bis zum Abschluss eine vorläufige Zeilenzahl. Die Grenze von 10.000 Ergebniszeilen bleibt bestehen.

#### Zuverlässigere veröffentlichte Joins

Bestehende Joins mit älteren Spaltenverweisen behalten nun ihre Zuordnung zu den Quelltabellen. Das verbessert auch Verknüpfungen zwischen importierten und Confluence-Tabellen sowie Ketten aus mehreren Joins.

#### Übersichtlichere Tabellen- und Makrosteuerung

Die Optionen Header, Data field und Visibility sind im Spalteneditor einheitlicher angeordnet. Die Großschreibung der Überschrift ist standardmäßig aktiviert, die nur im Editor geltende Sichtbarkeit steht neben Visible, und Store as erläutert Atlassian Store direkt vor Ort. Die beiden Simple Table-Makros haben im Confluence-Makroauswahldialog unterschiedliche Symbole.

### Version 3.3.0

Simple Metadata

Veröffentlicht am 5. Oktober 2026

#### Übersichtlichere und genauere Page Properties-Importe

Der Importfortschritt zählt jede Seite nur einmal, auch wenn Simple Metadata-Makros hinzugefügt werden. Processes zeigt Seitenzahlen, den Fortschritt der Makroplatzierung und übersichtlichere Auftragsdetails, ohne während der Verarbeitung zu springen. Eine verständlichere Meldung erklärt, wenn Confluence einen Page Properties-Bericht noch nicht indexiert hat.

#### Gut lesbare Statuswerte in Berichten

Statusfarben in Metadata Reports halten die Beschriftung lesbar, auch auf hellen und gelben Hintergründen.

#### Mehr Möglichkeiten für Metadaten

Der Page Properties-Import erhält die ursprünglichen Makros. Ask Rovo kann Berichte analysieren, wenn Rovo auf der Site und in den Berichtseinstellungen aktiviert ist. Ein geführter Schemaexport und das verbesserte Laden größerer Berichte erleichtern die Verwaltung.

### Version 3.2.0

Simple Metadata

Veröffentlicht am 5. Oktober 2026

#### Zuverlässigere Migrationen aus Page Properties

Beim Import wird der Fortschritt nach jeder Seite gespeichert. Nach Unterbrechungen lässt sich die Verarbeitung sicherer fortsetzen. Simple Metadata-Makros werden in einem separaten Schritt hinzugefügt; unter Processes sehen Sie Ergebnisse pro Seite und können fehlgeschlagene Platzierungen erneut versuchen.

#### Den passenden Bericht finden

Die Suche beschränkt Berichte auf den gewählten Bereich und das Label des Berichts. Auch Label-Vorschläge stammen aus diesem Bereich, sodass andere Berichte nicht mehr unnötig durchsucht werden.

#### Schemazugriff vor dem Import prüfen

Legen Sie Bereichs-, Seitenlabel- und Gruppenberechtigungen für das neue Schema ausdrücklich fest. Filter für Quellseiten werden nicht mehr automatisch zu Zugriffsbeschränkungen. Die abschließende Prüfung zeigt gewählte Einschränkungen und die Position des Erfassungsmakros; standardmäßig steht es oben auf der Seite.

### Version 3.1.0

Simple Metadata

Veröffentlicht am 5. Oktober 2026

#### Übersichtlichere Importe und einfachere Verwaltung

Suchen Sie Page Properties-Berichte oder wählen Sie einen Bereich und ein Label aus, prüfen Sie die vorgeschlagenen Felder und das Schema und verfolgen Sie den Hintergrundimport anhand des Live-Fortschritts und eines Ergebnisberichts für jede Seite.

#### Schemapakete mit Anleitung importieren

Nutzen Sie den geführten Import für JSON- oder YAML-Pakete mit einem geprüften Beispieldokument. Der Paketimport erstellt nur Schemata; Seitendaten übernehmen Sie über den Page Properties-Import.

#### Metadaten einfacher verwalten

Die Tabellen für Metadata, Schemas und Processes bieten einheitlichere Suche, Filter, Sortierung, Statusanzeigen, Aktionen und Seitennavigation. Mit den Exportoptionen lässt sich der Inhalt eines Metadatenpakets gezielter festlegen. Confluence-Daten werden im Hintergrund mit den Berechtigungen der Person gelesen, die den Import gestartet hat; größere Eintragslisten laden effizienter.

### Version 3.0.0

Simple Metadata

Veröffentlicht am 3. Oktober 2026

Erforderliche Berechtigungen geändert. Hinzugefügt: read:chat:rovo, read:confluence-content.all, read:attachment:confluence, read:template:confluence, write:template:confluence.

### Version 8.4.0

Simple Tables

Veröffentlicht am 29. September 2026

#### Live-Tabellen aus Confluence in einer Ansicht einrichten

Suche, Spalten und Vorschau bleiben für Page Properties und Confluence Content gemeinsam sichtbar. Nutzen Sie die einfache Suche oder CQL, wählen Sie Felder und Typen, ordnen Sie ausgewählte Felder per Drag-and-drop an und prüfen Sie die ersten zehn Zeilen. Page-Properties-Scans zeigen ihren Fortschritt und können gestoppt werden. Confluence-Statusfarben bleiben in der Vorschau lesbar.

#### Aktuelle Daten bei Bedarf laden

Aktuelle Confluence-Ergebnisse werden im selben Browser bis zu fünf Minuten lang wiederverwendet, getrennt nach Site, Konto, Seite und Quelle. Die veröffentlichte Tabelle und die Vorschau der Einstellungen teilen sich frische Ergebnisse. Mit dem Aktualisierungssymbol neben Suche und Filter laden Sie aktuelle Daten; beim Darüberfahren sehen Sie die letzte erfolgreiche Aktualisierung. Während der Anfrage zeigt das Symbol Fortschritt. Schlägt eine Aktualisierung fehl, behält die veröffentlichte Tabelle ihre bisherigen Zeilen.

#### Berechnete Spalten mit Hilfe erstellen

Der geführte Editor kombiniert Spalten, Zahlen und Text mit Operationen, Funktionen und Bedingungen. Im erweiterten Modus können Formeln direkt eingegeben werden. Gültige Berechnungen erscheinen vor dem Hinzufügen als Entwurf in der Tabellenvorschau. Wählen Sie Spalten anhand ihrer sichtbaren Überschriften: Bezüge bleiben bei Umbenennungen erhalten, fehlende oder zyklische Bezüge zeigen verständliche Fehler. Berechnungen funktionieren mit Aggregationen, Joins und Pivots unter Beachtung des Incognito-Schutzes.

#### Große Tabellen leichter durchsuchen

Bei gruppierten Tabellen zählt die Paginierung Gruppen der obersten Ebene und hält aufgeklappte Unterzeilen zusammen. Große Gruppen zeigen weitere Zeilen in 50er-Schritten; Berechnungen und Exporte verwenden weiterhin alle Zeilen. Nicht gruppierte Tabellen bieten bis zu 500 Zeilen pro Seite. Die Einstellungen speichern die Standardseitengröße mit dem Makro; jeder Leser kann für dieses Makro eine lokale Auswahl behalten.

#### Klarere Einstellungen und Filter

Neue Tabellen öffnen standardmäßig im Filtermodus; ausdrücklich gespeicherte Sucheinstellungen bleiben erhalten. Der aktive Modus ist deutlicher zu erkennen. Beim Schließen geänderter Einstellungen wählen Sie zwischen Weiter bearbeiten und Änderungen verwerfen. Gespeicherte Filtereinstellungen lassen sich leichter finden.

#### Datenquelle wählen und Dateien schneller prüfen

Ein Klick öffnet Einfügen, Page Properties, Confluence Content oder eine verfügbare Verknüpfung. Nach der Auswahl einer lokalen Datei oder eines Seitenanhangs erscheint eine eigene Tabellenvorschau, sobald die Datei gelesen wurde – noch vor der Tabellenkonfiguration. Live-Integrationen zeigen die Optionen Inkognito und Vertraulich nicht mehr an; sie gelten nur für geeignete statische Daten.

#### Mehr Kategorien als Enum erkannt

Spalten mit bis zu 25 unterschiedlichen Werten können jetzt automatisch als Enum erkannt werden, wenn sich ihre Werte häufig genug wiederholen. Farben werden nach Ausschöpfen der Palette erneut verwendet; die Anzahl der Farben begrenzt die Enum-Werte nicht.

### Version 8.3.0

Simple Tables

Veröffentlicht am 21. September 2026

#### Übersichtlichere Quellenauswahl und Live-Vorschauen

Simple Tables 8.3.0 erleichtert das Prüfen von Quelldaten und das Konfigurieren von Verknüpfungen vor der Veröffentlichung.

#### Ein klarerer Join-Assistent

Einheitliche Überschriften und gut lesbare Texte führen durch Quellenauswahl und Spaltenzuordnung. Nach der Auswahl beider Spalten zeigt eine kombinierte Vorschau bis zu fünf Ergebniszeilen und aktualisiert sich für INNER oder LEFT. Grüne Markierungen zeigen gleiche Spaltennamen und Typen, garantieren aber keine passenden Werte. Ordnen Sie die Quellkarten per Ziehen oder Tastatur um, ohne die Spaltenauswahl zu verlieren. Daten bearbeiten öffnet eine gespeicherte Verknüpfung erneut.

#### CSV und JSON beim Bearbeiten prüfen

Nach einer kurzen Schreibpause aktualisiert sich die Tabellenvorschau neben dem Editor. Sie zeigt bis zu fünf Zeilen; der Zähler erfasst alle erkannten Zeilen und Spalten. Der vollständige Datensatz bleibt für die Konfiguration erhalten. Leere Eingaben haben einen neutralen Zustand, unlesbare Daten erhalten klare Hinweise. Die Dateivorschau für CSV/JSON verwendet dasselbe Layout.

#### Einheitliche Bedienelemente und Illustrationen

Gemeinsame Illustrationen verbinden Quellenauswahl und Vorschauzustände. Die abschließenden Einstellungen verwenden Daten bearbeiten statt einer überflüssigen Zurück-Aktion. Lange CSV-Zeilen scrollen innerhalb des Editors, ohne Vorschau oder Zähler zu überdecken.

### Version 8.2.0

Simple Tables

Veröffentlicht am 14. September 2026

#### Atlassian Store: Speicherverwaltung für Enterprise-Teams

Simple Tables bietet mit  **Atlassian Store**  eine Forge-Speicheroption für statische Tabellenzeilen. Teams wählen den Speicherort ihrer Daten, während Confluence-Administratoren die für Editoren erlaubten Strategien festlegen.

#### Quellzeilen bei Atlassian speichern

- Speichern Sie Zeilen im Atlassian-gehosteten Forge-Speicher, getrennt von Seiteninhalt und Seitenanhängen.

- Nutzen Sie Verschlüsselung und Datenresidenz der Atlassian-Plattform ohne eine von Simpleasyty gehostete Datenbank für Tabellendaten.

- Die Forge-Quelldaten werden nicht als Seiteninhalt oder Anhang exportiert. Gerenderte Daten bleiben für berechtigte Leser sichtbar; aktivierte Tabellendownloads bleiben verfügbar.

#### Eine Site-Richtlinie, eine Wahl für jede Tabelle

- Verwalten Sie den Speicher unter  **Apps → Simple Tables → Einstellungen** . Nur Confluence-Administratoren sehen diesen Tab.

- Aktivieren Sie Seiteninhalt, Anhang und Atlassian Store. Legen Sie den Standard durch Umordnen der aktivierten Strategien fest.

- Editoren wählen unter  **Speichern als**  eine erlaubte Strategie. Bestehende Tabellen laden weiterhin aus ihrem aktuellen Speicher; die Richtlinie gilt beim erneuten Speichern.

#### Vertraulich verwendet Atlassian Store

- Das Aktivieren von  **Vertraulich**  wählt automatisch Atlassian Store und sperrt die Speicherwahl, solange die Kennzeichnung aktiv ist.

- Hat der Administrator Atlassian Store nicht aktiviert, ist der Schalter gesperrt und fordert den Editor auf, einen Administrator zu kontaktieren.

- Die Kennzeichnung bleibt ein Hinweis zur Handhabung. Confluence-Berechtigungen steuern den Zugriff; ein Speicherwechsel löscht keine früheren Anhänge, Seitenhistorien oder exportierten Kopien.

#### Inkognito schützt Spaltenwerte in Atlassian Store

- Das Aktivieren von  **Inkognito**  wählt und sperrt automatisch Atlassian Store, genau wie Vertraulich. Erforderlich sind eine geeignete statische Tabelle und die Aktivierung von Atlassian Store durch einen Administrator.

- Das Seitenbearbeitungsrecht wird auf dem Server geprüft. Leser ohne dieses Recht erhalten keine geschützten Werte; die gesamte Spalte bleibt in ihrer Tabelle ausgeblendet. Die Tabelle wartet auf Daten und Berechtigungsprüfung, statt eine abdeckende Ebene anzuzeigen.

- Der Schutz umfasst auch Spalten mit demselben Datenfeld und davon abhängige berechnete Spalten. Vollbild, Filter, Gruppierung, Pivot-Tabellen, Downloads, Joins und Rovo verwenden nur Daten, auf die der jeweilige Nutzer zugreifen darf.

- Bestehende Inkognito-Tabellen erhalten diesen Schutz beim erneuten Speichern in Atlassian Store. Frühere Seitenversionen, Anhänge und exportierte Kopien bleiben unverändert.

#### Übersichtlicher im Alltag

- Eine kompakte Kennzeichnung zeigt den Speicherort neben der Seitennavigation.

- Einheitliche Editor-Steuerelemente und Scrollleisten, stabile Tabellenrahmen und abgerundete Ecken beim Scrollen sowie kein kurzes Aufblitzen der Einstiegsseite beim Öffnen der Einstellungen.

- Speichereinstellungen und Anleitungen sind auf Englisch, Deutsch und Japanisch verfügbar.

### Version 8.1.0

Simple Tables

Veröffentlicht am 12. September 2026

Version 8.1.0 aktualisiert  **Simple Tables**  mit übersichtlicheren Tabellen-Steuerelementen, einheitlicheren Einstellungen und einfacherem Zugang zu Einstiegshilfen und Support. Die Verbesserungen gelten sowohl für das  **Simple Table macro**  als auch für das  **Simple Table with Body macro** .

#### Leichter lesen und navigieren

- Überarbeitete Tabellendesigns mit abgerundeten Ecken, dezenten Rahmen und einer kompakteren Such- und Filterleiste.

- Deutlichere Anzeigen für Sortierrichtung und Priorität, besser lesbare verschachtelte Gruppen sowie einheitliche Datums- und Enum-Markierungen. Neue automatisch zugewiesene Enum-Farben verwenden sanftere Hintergründe; gespeicherte Enum-Farben bleiben erhalten.

- Die Seitennavigation passt sich schmalen Bereichen an und bietet einen deutlicheren Tastaturfokus sowie verbesserte Ansagen für Screenreader.

#### Einfachere Tabelleneinrichtung

- Einheitlichere Steuerelemente für Spalten-, Anzeige- und Formatierungseinstellungen, eine kompakte Spaltenliste und deutlichere Hinweise auf Inhalte, die nur für Bearbeiter sichtbar sind.

- Formelvorlagen lassen sich per Klick einfügen. Lange Formelvorschauen und Fehlermeldungen werden vollständig angezeigt; die Datumsformatvorschau steht direkt neben der Auswahl.

- Eine vereinfachte Willkommensseite bietet Anleitungen für beide Makros sowie direkten Zugang zu Dokumentation und Support auf Englisch, Deutsch und Japanisch.

#### Fehlerbehebungen

- Große Tabellenseiten bleiben im Scrollbereich, Inhalte werden an abgerundeten Ecken korrekt begrenzt, und die Auswahl der Zeilenanzahl bleibt verfügbar, nachdem eine Größe gewählt wurde, die alle Zeilen umfasst.

- Gruppen- und Summenzeilen verwenden die gewählte Zusammenfassungshintergrundfarbe oder übernehmen die Spaltenfarben, wenn kein eigener Hintergrund festgelegt ist.

- Die Auswahlfelder für Page Properties wurden verbessert. Beim Wechsel des Bereichs wird das ausgewählte Label zurückgesetzt.

- Unerwünschtes Scrollen in den Registerkartenüberschriften der Einstellungen wurde behoben. Vorhandene benutzerdefinierte Designfarben bleiben erhalten.

### Version 2.1.0

Simple Metadata

Veröffentlicht am 10. September 2026

#### Erste öffentliche Version — jetzt im Atlassian Marketplace

Simple Metadata 2.1.0 macht Confluence-Cloud-Seiten zu strukturierten, validierten Daten. Definieren Sie ein gemeinsames Schema, erfassen Sie einheitliche Datensätze direkt im Arbeitskontext Ihres Teams und führen Sie diese in einem Bericht zusammen.

#### Einmal definieren, auf vielen Seiten nutzen

Erstellen Sie wiederverwendbare Schemata mit typisierten Feldern, Pflichtwerten, Validierung und Standardwerten. Beginnen Sie mit einer Vorlage und steuern Sie die Verfügbarkeit über Bereichs-, Label- und Gruppenberechtigungen.

#### Metadaten direkt im Arbeitskontext erfassen

Fügen Sie einer Seite das Makro Simple Metadata hinzu und erfassen Sie Werte über ein schemagesteuertes Formular. Wählen Sie ein normales, kompaktes oder Kartenlayout und konfigurieren Sie die Sichtbarkeit der Felder sowie den Verlauf auf der Seite.

#### Seitendaten in hilfreiche Berichte verwandeln

Führen Sie Einträge mit dem Makro Simple Metadata Report zusammen: mit konfigurierbaren Spalten und typisierten Filtern für indexierte Felder. Aktivieren Sie Suche, Sortierung, Gruppierung, Vollbild und CSV-Download für Lesende.

#### Änderungen nachvollziehbar halten

Prüfen Sie den Eintragsverlauf und Schemarevisionen, exportieren Sie Schemata und Daten und sehen Sie sich die Auswirkungen von Schemaänderungen an, bevor Sie bestehende Einträge abgleichen.

### Version 8.0.0

Simple Tables

Veröffentlicht am 9. September 2026

Version 8.0.0 führt  **Tabellenverknüpfungen**  ein: Kombinieren Sie Daten aus zwei veröffentlichten Simple Tables auf derselben Confluence-Seite in einer Live-Tabelle, ohne Zeilen manuell zu kopieren.

#### Neu: Tabellen verbinden

- Wählen Sie  **Simple Tables verknüpfen**  als Datenquelle im Simple-Table-Makro. Durchsuchen Sie Tabellen nach ihrer Position auf der Seite und ihren Spaltennamen, prüfen Sie die Vorschau und wählen Sie aus jeder Quelle die passende Verknüpfungsspalte.

- Mit einem  **Inner Join**  zeigen Sie nur übereinstimmende Zeilen. Mit einem  **Left Join**  behalten Sie alle Zeilen der ersten Tabelle und ergänzen passende Daten aus der zweiten.

- Kombinieren Sie Tabellen aus dem  **Simple-Table-Makro**  oder dem  **Simple-Table-with-Body-Makro** . Auch bestehende Verknüpfungen können als Quellen dienen; Schutzmechanismen verhindern Zirkelbezüge.

- Nutzen Sie im Ergebnis die gewohnten Tabellenfunktionen: Sortieren, Filtern, Gruppieren, berechnete Spalten und Exporte.

#### Erste Schritte

- Veröffentlichen Sie mindestens zwei Simple Tables auf derselben Seite. Fügen Sie anschließend ein Simple-Table-Makro ein und wählen Sie  **Simple Tables verknüpfen** .

- Wählen Sie die linke und rechte Tabelle, ihre Verknüpfungsspalten und den Verknüpfungstyp. Konfigurieren Sie dann das Ergebnis und veröffentlichen Sie die Seite.

- Verbinden Sie beispielsweise eine Projekttabelle über eine gemeinsame Verantwortlichen-ID mit einem Verzeichnis der Verantwortlichen. Mit einem Left Join bleiben Projekte auch ohne passenden Verzeichniseintrag erhalten.

#### Vor dem Verknüpfen

- Verknüpfungen lesen die zuletzt veröffentlichte Quellkonfiguration. Veröffentlichen Sie Änderungen an den Quelltabellen, damit sie im Ergebnis erscheinen; noch nicht veröffentlichte Änderungen im Seiteneditor werden nicht berücksichtigt.

- Leere Verknüpfungswerte stimmen nicht überein. Die Werte müssen denselben Datentyp haben: Eine Zahl stimmt nicht mit denselben als Text gespeicherten Ziffern überein. Mehrere Treffer erzeugen mehrere Ergebniszeilen.

### Version 7.5.0

Simple Tables

Veröffentlicht am 9. September 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 7.2.0

Simple Tables

Veröffentlicht am 15. August 2026

Aktualisierung der Version. Der öffentliche Marketplace-Eintrag enthält keine detaillierte Änderungsliste.

### Version 7.0.0

Simple Tables

Veröffentlicht am 2. August 2026

Erforderliche Berechtigungen geändert. Hinzugefügt: read:task:confluence, write:task:confluence.

## 2025

### Version 2.4.0

Simple Tables

Veröffentlicht am 14. Juli 2025

Führt berechnete Spalten, Zugriff auf verschachtelte JSON-Felder und Zahlenformate für Währung, Dezimalzahlen und kompakte Werte ein.

### Version 2.1.0

Simple Tables

Veröffentlicht am 30. Juni 2025

Erste öffentliche Version. CSV und JSON aus Upload, Seitenanhängen oder Zwischenablage; Spaltensteuerung, Fußzeilenaggregation, Zeilennummern, Sortierung, Suche und CSV-Export. Diese Version speichert Tabelleninhalt und Einstellungen in der Confluence-Seite.
