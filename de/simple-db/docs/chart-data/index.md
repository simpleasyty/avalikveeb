---
url: https://simpleasyty.com/de/simple-db/docs/chart-data/
language: de
---

DIAGRAMME

# Diagrammdaten, Berechnungen und Filter

Die Diagrammgrundlage mit verschachtelten Gruppen, Datumsperioden, Zahlenbereichen, Berechnungen, Filtern und Top N aufbauen. Ergebnisse anhand ihrer beitragenden Zeilen prüfen.

## Den Ort der Zusammenfassung wählen

Mit einzelnen Datensätzen beginnen, wenn der Diagrammeditor verschiedene Gruppierungen erkunden soll. Eine SQL-Zusammenfassung verwenden, wenn SQL bereits die benötigten Kennzahlen berechnet. SELECT-Anweisungen mit GROUP BY oder erkannten Aggregatfunktionen gelten für Suggested Charts als zusammengefasste Ergebnisse.

Bei einem zusammengefassten Ergebnis mit einer Zeile pro Monat und Umsatzsumme Monat und Summe direkt unter Chart zuordnen. Eine weitere Data-Gruppierung ist eine bewusste zweite Aggregation. Der Durchschnitt monatlicher Durchschnitte entspricht nicht dem Durchschnitt aller Originaldatensätze.

## Die Verarbeitungsreihenfolge

Data-Einstellungen werden in dieser Reihenfolge auf das geladene Ergebnis angewendet. So erklärt sich, warum ein Filter sämtliche Summen verändert und eine Top-N-Begrenzung Other erhalten kann.

| Schritt | Wirkung |
| --- | --- |
| 1. Filtern | Originale Ergebniszeilen behalten, die alle Diagrammfilter erfüllen. |
| 2. Gruppieren | Diese Zeilen nach Kategorien, Perioden oder Bereichen organisieren. |
| 3. Berechnen | Gewählte Werte aus den beitragenden Zeilen jeder Gruppe berechnen. |
| 4. Sortieren | Die Zusammenfassung nach gewählter Gruppe oder Kennzahl ordnen. |
| 5. Begrenzen | Die ersten N äußeren Kategoriegruppen behalten, den Rest optional als Other zusammenfassen. |

## Kategorien und Datumswerte gruppieren

Unter Data → Group by eine Spalte wählen. Für Vergleiche wie Monat aufgeteilt nach Region eine zweite Gruppe ergänzen. Die erste Gruppe ist die äußere Ebene; durch Verschieben die Hierarchie ändern. Die Diagrammeignung hängt von dieser Form ab: Die meisten Diagramme verwenden eine oder zwei Gruppen.

Für Datumswerte Year, Quarter, Month, Week oder Day wählen. Hour wird bei Zeitstempeln mit Uhrzeiten angeboten, sofern der Zeitraum es zulässt. Das Menü nennt die Gruppenzahl je Periode. DB-Diagramme verwenden UTC für Gruppierung und Filter; Wochen beginnen montags. Ein Zeitstempel nahe Mitternacht kann dadurch zu einem anderen Tag als im lokalen Kalender gehören.

## Zahlen nach Bereichen gruppieren

Numerische Felder lassen sich nach exaktem Wert oder Bereich gruppieren. Einzelwerte passen zu wenigen Bewertungen oder Mengen. Bereiche eignen sich für Verteilungen wie Bestellbeträge oder Antwortzeiten.

Mit den vorgeschlagenen gleich breiten Bereichen beginnen und die Grenzen bei Bedarf über den Regler mit mehreren Griffen an fachlich sinnvolle Schwellen anpassen. Gleich breite Bereiche folgen der aktuellen Datenspanne; eigene Grenzen behalten die gewählten inneren Schwellen. Gruppenbeschriftungen und Anzahlen in der Vorschautabelle prüfen.

## Die Berechnung wählen

Einen Wert ergänzen, eine Spalte auswählen und ihre Berechnung festlegen. Den Namen so ändern, dass Leser die Kennzahl verstehen. Gruppierung ohne ausdrücklichen Wert ergänzt Count of rows; der erste eigene Wert ersetzt diese automatische Anzahl.

| Berechnung | Bedeutung |
| --- | --- |
| Count of rows | Alle beitragenden Ergebniszeilen, ohne Wertespalte. |
| Sum | Summe der numerischen Werte einer Gruppe. |
| Average | Mittelwert der verfügbaren numerischen Werte. |
| Minimum / Maximum | Kleinster bzw. größter verfügbarer numerischer Wert. |
| Median | Mittlerer Zahlenwert; hilfreich bei Ausreißern, die den Durchschnitt verzerren. |
| Count | Anzahl nicht leerer Werte in der gewählten Spalte. |
| Count distinct | Anzahl unterschiedlicher nicht leerer Werte in der gewählten Spalte. |

## Die fachliche Bedeutung erhalten

Zahlen unterstützen numerische Berechnungen und Zählungen; andere Spaltentypen unterstützen Anzahl und eindeutige Anzahl. Leere Werte werden bei Wertberechnungen ausgeschlossen, die Zahl 0 ist dagegen ein Wert. Count of rows und Count einer nullable Spalte können deshalb abweichen.

Vorschläge summieren numerische Beträge normalerweise. Für Bewertungen, Zeitdauern oder andere nicht additive Messwerte selbst Average oder Median wählen. Primärschlüssel, Prozentsätze und bereits berechnete Durchschnitte nicht allein wegen ihres Zahlentyps summieren. Verhältnisse von Summen, gewichtete Mittelwerte, Joins und eigene Formeln in SQL berechnen.

## Vor der Berechnung filtern

Einen Filter ergänzen oder das Filtersymbol im Spaltenkopf der Vorschautabelle verwenden. Enum- und boolesche Spalten bieten Checklisten mit Anzahlen unter den anderen Filtern. Zahlen bieten Bereiche, Datumswerte relative Schnellauswahlen oder einen Datumsbereich und Text die Bedingung contains. Vorhandene Filter-Chips bearbeiten oder entfernen, um die Auswahl zu erweitern.

Alle Diagrammfilter müssen erfüllt sein. Ein Datumsbereich schließt seinen letzten Tag ein. Relative Filter wie letzte 30 Tage verwenden den beim Öffnen der Ansicht übergebenen Zeitpunkt in UTC; für eine neue Auswertung das Ergebnis aktualisieren oder erneut öffnen. Die Filter ändern die geladenen Diagrammdaten, nicht Datenbankabfrage oder Zugriffsrechte.

## Sortieren und führende Kategorien behalten

Unter Sort eine Zusammenfassungsspalte und Richtung wählen. Für die größten Kategorien die passende Kennzahl absteigend sortieren, bevor Only top N gesetzt wird. Top N behält die ersten N Gruppen in dieser Reihenfolge; es erstellt nicht automatisch eine Rangfolge nach dem höchsten Wert.

Top N wirkt auf die äußere Kategoriegruppe statt auf eine Datumsachse. Other aktiviert lassen, um die restlichen Gruppen zusammenzufassen, oder deaktivieren, um sie wegzulassen. Other wird aus den beitragenden Originalzeilen berechnet; ein Durchschnitt wird damit neu berechnet statt aus Gruppendurchschnitten gemittelt.

## Die Vorschautabelle als Arbeitsfläche nutzen

Die Tabelle zeigt aktuelle Zusammenfassung, verschachtelte Gruppen, Summen und beitragende Quellzeilen. Gruppen aufklappen und weitere Zeilen in 50er-Schritten laden. Andere Quellfelder können abgeschwächt erscheinen, wenn sie nicht zur Zusammenfassung gehören. Spaltenkopfaktionen entsprechen Data: gegebenenfalls sortieren, gruppieren, zusammenfassen und filtern.

Bei einer bereits zusammengefassten Tabelle die X/Y-Zuordnungen unter Chart verwenden; die Gruppierungs- und Zusammenfassungskürzel im Spaltenkopf werden für diese direkten Darstellungen nicht angeboten. Aufklappen, Blättern und Scrollen dienen nur der vorübergehenden Prüfung und ändern das gespeicherte Diagramm nicht. Beim Test eines Vorschlags bleibt die Tabelle schreibgeschützt.

## Wenn eine Gruppierung nicht verfügbar ist

Der Editor vermeidet Auswahlmöglichkeiten, die voraussichtlich mehr als 500 Zusammenfassungsgruppen erzeugen, einschließlich der kombinierten Größe verschachtelter Gruppen. Eine gröbere Datumsperiode, weniger Bereiche oder weniger Kategorien wählen. Manche konstanten oder überwiegend leeren Spalten stehen als sinnvolle Gruppen nicht zur Verfügung; die Auswahl erklärt den Grund.

Lässt eine Datenänderung kein passendes Diagramm übrig, kann der Editor die Dateneinstellungen behalten und eine geeignete Darstellung verlangen. Den Hinweis und die Chart-Registerkarte prüfen, statt von einer verlorenen Datenänderung auszugehen. Große Datenmengen vor dem Zeichnen in SQL reduzieren.

- [Diagrammtypen und Zuordnung](https://simpleasyty.com/de/simple-db/docs/chart-types/)

- [Speicherung und SQL-Grenzen](https://simpleasyty.com/de/simple-db/docs/storage-and-limits/)
