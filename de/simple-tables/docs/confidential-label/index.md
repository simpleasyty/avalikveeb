---
url: https://simpleasyty.com/de/simple-tables/docs/confidential-label/
language: de
---

ANZEIGE

# Vertraulichkeitskennzeichnung

Kennzeichnen Sie eine statische Tabelle als vertraulich und speichern Sie ihre Zeilen in Atlassian Store. Beim Einschalten von Vertraulich wechselt Speichern als automatisch zu Atlassian Store und über der Tabelle erscheint ein Hinweis. Hat Ihr Administrator Atlassian Store nicht aktiviert, können Sie Vertraulich nicht einschalten: Neben dem deaktivierten Schalter erscheint die Aufforderung, Ihren Administrator um die Aktivierung zu bitten.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134709249)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Den Hinweis dort platzieren, wo er gebraucht wird

Aktivieren Sie die Kennzeichnung in den Anzeigeeinstellungen und kombinieren Sie sie anschließend mit den Berechtigungen und Freigabehinweisen Ihrer Organisation.

- 1

### Speicherrichtlinie prüfen

Ein Confluence-Administrator aktiviert Atlassian Store unter Apps → Simple Tables → Einstellungen. Verwenden Sie eine statische Tabelle mit höchstens 5 MB serialisierten Daten.

- 2

### Anzeigeeinstellungen öffnen

Bearbeiten Sie das Makro und öffnen Sie Anzeige in den Tabelleneinstellungen.

- 3

### Gruppe Kontext öffnen

Aktivieren Sie Vertraulich in der Gruppe Kontext. Dadurch wird Atlassian Store ausgewählt und die Speicherwahl gesperrt. Ist die Option nicht verfügbar, bitten Sie Ihren Administrator, Atlassian Store zu aktivieren. Die Quelle muss statisch und höchstens 5 MB groß sein.

- 4

### Makro speichern

Speichern oder veröffentlichen Sie die Seite. Leser sehen einen roten Hinweis über der Tabelle.

- 5

### Seitenrichtlinie anwenden

Nutzen Sie die Kennzeichnung zusammen mit passenden Freigabehinweisen und Berechtigungen für Seite, Bereich und Organisation.

Tipp

**Ist Vertraulich gesperrt, lesen Sie die Erklärung neben dem Schalter** . Bitten Sie einen Administrator, Atlassian Store unter Apps → Simple Tables → Einstellungen zu aktivieren. Die Tabelle muss eine statische Quelle verwenden und die Grenze von 5 MB einhalten. Die Option wartet außerdem, bis Speichereinstellungen und Daten geladen sind. Eine bestehende Kennzeichnung können Sie weiterhin ausschalten.

## Beispiel: sensible Planungsansicht markieren

Ein Planungsteam teilt anstehende Initiativen, Budgetspannen und interne Notizen mit berechtigten Mitgliedern.

Zugriff zuerst begrenzen

Nutzen Sie Confluence-Berechtigungen, damit nur die vorgesehenen Mitglieder die Planungsseite öffnen können. Die Vertraulichkeitskennzeichnung ersetzt diese Zugriffskontrolle nicht.

Tabelle deutlich kennzeichnen

Aktivieren Sie Vertraulich, wenn die Tabelle sensible Initiativen, Budgetspannen oder interne Notizen enthält. Der vollbreite Hinweis erscheint vor den Zeilen und setzt den Kontext vor der eigentlichen Arbeit.

Richtlinie verständlich machen

Kombinieren Sie den Hinweis mit den Freigabe- und Handhabungsregeln Ihrer Organisation. Berechtigte Leser wissen dadurch, dass Inhalte sorgfältig behandelt werden müssen, auch wenn die Tabelle interaktiv bleibt.

Ergebnis

Berechtigungen entscheiden, wer die Seite sehen darf; die Kennzeichnung erinnert diese Personen daran, wie die Inhalte zu behandeln sind. Die Kennzeichnung selbst fügt keine Verschlüsselungsschicht hinzu und verbirgt oder schwärzt keine Daten.

## Hinweis zur Handhabung, keine Zugriffskontrolle

Vertraulich verbindet einen sichtbaren Hinweis zur Handhabung mit Atlassian Store für die Quellzeilen. Die Kennzeichnung fügt keine eigene Zugriffsbeschränkung oder Verschlüsselungsschicht hinzu. Confluence-Berechtigungen steuern weiterhin die Zielgruppe; aktivierte Tabellendownloads bleiben verfügbar. Ein Speicherwechsel löscht keine früheren Seiteninhalte, Anhänge, Historien oder exportierten Kopien.

WEITERFÜHRENDE EMPFEHLUNGEN

## Signal mit den richtigen Kontrollen verbinden

Vertraulich bleibt eine Kennzeichnung für die Handhabung. Inkognito beschränkt ausgewählte Spaltenwerte über Atlassian Store und serverseitige Prüfungen des Confluence-Bearbeitungsrechts. Lesen Sie die Inkognito-Anleitung und prüfen Sie Exportaktionen für sensible Daten.

[**Incognito-Modus** Halten Sie Details nur für Editoren aus der Leseransicht heraus.](https://simpleasyty.com/de/simple-tables/docs/incognito-mode/)[**Spalten ausblenden** Halten Sie die sichtbare Tabelle auf den vorgesehenen Kontext fokussiert.](https://simpleasyty.com/de/simple-tables/docs/hide-column/)[**Downloads** Erstellen Sie einen wiederverwendbaren CSV- oder XLSX-Schnappschuss des Ergebnisses.](https://simpleasyty.com/de/simple-tables/docs/download-csv-excel/)

[Speicheranforderungen und Sicherheitsgrenzen von Atlassian Store →](https://simpleasyty.com/de/simple-tables/docs/forge-storage/)
