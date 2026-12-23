---
url: https://simpleasyty.com/de/simple-db/docs/result-views/
language: de
---

SEITENMAKROS & ANSICHTEN

# Wiederverwendbare Ergebnisansichten erstellen und verwalten

Vorschau, Anzeige und Spalten konfigurieren und Darstellungen an Tabelle oder Abfrage speichern.

## Eine Quelle, mehrere Darstellungen

Eine Ergebnisansicht ist eine benannte Darstellung von Abfrageergebnissen, kein CREATE VIEW und keine Kopie der Zeilen. Auf derselben Quelle können eine operative Detailtabelle und eine zusammengefasste Managementdarstellung liegen. Name und optionale Beschreibung helfen bei der Auswahl.

## Mit schreibgeschützter Vorschau konfigurieren

Eine Abfrage ausführen und New view oder die Einstellungen eines Ergebnis-Tabs öffnen. Der Dialog zeigt geladene Zeilen während Änderungen an Name, Description und Visualization. Die Vorschau ist schreibgeschützt. Table, Chart, Cards und Metrics sind für geeignete Leseergebnisse ohne gesonderte Darstellungsschalter verfügbar. Chart bietet Suggested, Data, Chart und Style mit einer Live-Datentabelle.

## Display: Leserfunktionen wählen

Display steuert Search & Filter bar, anfänglichen Search-/Filter-Modus, gespeicherte Bedingungen, Hide for readers, Sorting, Grouping, Row numbering und Page size. Viewer actions enthält gegebenenfalls Refresh und Download as CSV. Gruppierung schaltet Bearbeitung aus. Suche, Filter und Seitengröße beziehen sich auf geladene Ergebnisse, nicht auf sämtliche Datenbankzeilen.

## Columns: Sichtbarkeit und Formate

Unter Columns Felder ordnen, Header ändern, Visible/Hidden wählen und Feldtypen sowie Formate konfigurieren. Data field bleibt die SQL-Ergebnisspalte. Anzeigename und Währungsformat ändern die Darstellung, nicht das SQL-Schema. Versteckte Spalten und ausgeblendete Filter sind keine Zugriffsbeschränkung.

## Editing: nur für schreibbare Ergebnisse

Wenn Quelle und Primärschlüssel-Herkunft CRUD erlauben, bietet Editing für Edit rows und Insert rows die Modi Off, Inline oder Form sowie Allow delete. Cards unterstützen Inline-/Formularbearbeitung und Einfügen per Formular. Gruppierung und Tabellenbearbeitung schließen sich aus. Die Bedienoptionen verleihen keine Rechte; jeder Schreibzugriff benötigt weiterhin Quellrechte des Lesers. Aggregierte Ergebnisse, etwa Anzahlen je Deal-Phase, sind schreibgeschützt.

## Apply, speichern und Standard verwalten

Apply aktualisiert die aktuelle Ansicht, speichert einen Entwurf aber nicht automatisch an der Quelle. Über das Speichersymbol im Ansichts-Tab Ansicht und Einstellungen an Abfrage oder Tabelle sichern. Beim Entfernen der gespeicherten Version bleibt ein lokaler Entwurf. Zum Speichern von Quellansichten ist Write nötig; das Makro wird separat gespeichert.

Unter Properties → Result views gespeicherte Namen, Beschreibungen und Darstellungsarten prüfen. Mit Write Einträge ordnen, Set as default wählen und gespeicherte Empfehlungen entfernen. Die Standardansicht öffnet zuerst. Admin verwaltet Restrictions und Schema und ersetzt weder das Speichern noch das Veröffentlichen der Darstellung.

## Auf Seiten wiederverwenden

Im Makroeditor Quelle und verfügbare Ergebnisansicht wählen, Parameter prüfen und Makro speichern. Dieselbe Quelle kann mehrere Seiten bedienen, ohne Zeilen zu kopieren. Leserfilter ändern geladene Ergebnisse; SQL WHERE, ORDER BY und LIMIT bestimmen die abgerufenen Datensätze.

## Gemeinsame Ansichten im Makro-Editor verwalten

Mit Schreibzugriff auf die ausgewählte Quelle speichert New view das aktuelle Layout als wiederverwendbare Quellansicht. Bearbeiten Sie eine gespeicherte Ansicht, um Namen, Beschreibung oder Visualisierung zu ändern, oder löschen Sie sie nach Bestätigung. Diese Änderungen betreffen die gemeinsamen Quellvorlagen unabhängig vom Speichern des Makros. Prüfen Sie vor Änderungen andere Seiten, die dieselbe Ansicht verwenden.
