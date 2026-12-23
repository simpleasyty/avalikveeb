---
url: https://simpleasyty.com/de/simple-db/docs/suggested-charts/
language: de
---

DIAGRAMME

# Suggested Charts – Diagrammvorschläge

Nützliche Fragen in Abfrageergebnissen entdecken. Suggested Charts schlägt Gruppierung, Berechnung und Diagramm gemeinsam vor, mit Live-Vorschauen zum Anpassen und Speichern.

## Mit einer Frage statt einer Achse beginnen

Eine neue Chart-Ansicht öffnen und Suggested wählen. Simple DB untersucht verfügbare Spalten und Werte und schlägt sinnvolle Lesarten vor: einen Betrag im Zeitverlauf, eine Aufschlüsselung nach Region, eine Anzahl nach Status oder eine Beziehung zwischen zwei Zahlen.

Jede Karte zeigt ein Live-Minidiagramm, einen Titel, eine kurze Begründung und den Diagrammtyp. Ein Vorschlag kann auch die Daten vorbereiten: Er kann eine Datumsperiode wählen, eine Kategorie gruppieren, eine Summe oder Anzahl berechnen, sortieren und die führenden Kategorien behalten. Diese Vorbereitung unter Data und in der Tabelle unter der Vorschau prüfen.

## Welche Fragen die Vorschläge finden können

Die Ideen hängen von den Spalten und Werten des geladenen Ergebnisses ab. Die Beispiele zeigen mögliche Fragen, keine feste Auswahl für jede Abfrage.

| Verfügbare Daten | Mögliche Idee | Zu prüfen |
| --- | --- | --- |
| Datum und numerischer Betrag | Betrag pro Monat oder passender Periode | Gewählte Datumsperiode und Berechnung. |
| Wenige Kategorien und eine Zahl | Betrag nach Region als Ring- oder Balkendiagramm | Ob die Zahlen vergleichbare Anteile darstellen. |
| Datumswerte ohne Betrag | Anzahl der Datensätze im Zeitverlauf | Die Zeilenanzahl zählt Ergebniszeilen, etwa Bestellpositionen. |
| Datum, Kategorie und Betrag | Monatlicher Betrag nach Region aufgeteilt | Verglichene Gruppen, Aufteilung und Summe. |
| Viele wiederholte Kategorien und ein Betrag | Rangfolge führender Kategorien und Other | Sortierung, Top N und Umgang mit dem Rest. |
| Zwei Kategorien und eine Zahl | Vergleich mit Aufteilung nach zweiter Kategorie | Welche Kategorie die äußere Gruppe bildet. |
| Zwei numerische Spalten | Streudiagramm ihrer Beziehung | Kennungen und Codes sind keine sinnvollen Messwerte. |
| Kategorien ohne Betrag | Anzahl der Datensätze nach Kategorie | Ob Zeilen oder eindeutige Entitäten die Frage beantworten. |

## Zwei Wege, auf den Daten aufzubauen

From your columns schlägt einen vollständigen Ansatz aus dem Quellergebnis vor, bei Bedarf einschließlich Gruppierung und Berechnung. Einzelne Bestellzeilen können so ohne weitere GROUP BY-Abfrage zu einem monatlichen Umsatztrend werden.

For your table as it is bietet unterschiedliche Darstellungen der aktuellen Zusammenfassung und erhält deren Datenform. Other ideas from your columns untersucht andere Zusammenfassungen des ursprünglichen Ergebnisses. Eine bereits durch GROUP BY oder Aggregatfunktionen zusammengefasste Abfrage wird erkannt und kann direkt gezeichnet werden; vor weiterer Aggregation die Zuordnung prüfen.

## Die Vorauswahl lesen

Suggested zeigt zunächst bis zu vier Karten. + N more blendet weitere Ideen ein; die Vorauswahl umfasst höchstens sechs. Die Liste bevorzugt nützliche, abwechslungsreiche Optionen statt jeder möglichen Kombination. In use kennzeichnet den aktuell angewendeten Vorschlag, solange er noch passt.

Datumswerte, Zahlen, Enum- und boolesche Felder, wiederholte Kategorien und die Anzahl unterschiedlicher Werte bestimmen die Ideen mit. Konstante oder überwiegend leere Spalten, eindeutige Textkennungen und lange Freitexte eignen sich weniger. Bei einem einfachen Ergebnis ist eine kürzere Liste normal.

## Die erste Idee auswählen

Wenn noch kein Diagramm existiert, übernimmt ein Klick auf eine Karte die Idee direkt in den Entwurf. Vorschau, zusammenfassender Satz und Datentabelle ändern sich gemeinsam. Solange das Diagramm dem zuletzt übernommenen Vorschlag entspricht und nicht angepasst wurde, lassen sich weitere Karten direkt vergleichen.

Das Auswählen eines Vorschlags speichert keine Quellansicht. Anschließend unter Data Berechnung und Filter prüfen, Chart oder Style bei Bedarf anpassen, Apply wählen und die Ansicht über ihren Studio-Tab speichern.

## Eine Alternative zu einem angepassten Diagramm testen

Wurde ein Diagramm bearbeitet oder aus einer gespeicherten Ansicht geladen, startet ein anderer Vorschlag zunächst einen Test in der Vorschau. Das Testbanner erklärt ersetzte Einstellungen wie Gruppen, Werte, Sortierung, Top N oder Diagrammtyp sowie erhaltene Einstellungen. Filter und eigener Titel bleiben erhalten; kompatible Stiloptionen werden übernommen.

Use this übernimmt den Test als einen rückgängig machbaren Schritt. Back to my chart kehrt zurück. Escape oder das Verlassen von Suggested beendet den Test ebenfalls. Währenddessen zeigt die Tabelle die Daten der getesteten Idee mit deaktivierter Bearbeitung; der zusammenfassende Satz beschreibt bis zur Annahme weiterhin das eigene Diagramm.

## Die Idee weiterentwickeln

Ein Vorschlag ist ein Ausgangspunkt. Month durch Quarter ersetzen, Sum in Average ändern, eine zweite Kategorie ergänzen oder den Datumsbereich eingrenzen. Unter Chart geeignete Typen vergleichen und unter Style Beschriftungen und Farben verbessern.

Suggested Charts und Auto erfüllen verschiedene Aufgaben. Ein Vorschlag kann Datenvorbereitung und Darstellung wählen. Auto auf der Registerkarte Chart wählt eine passende Darstellung für die aktuellen Dateneinstellungen. Eine ausdrücklich gewählte Darstellung bleibt erhalten, solange sie passt; wird sie durch eine Datenänderung inkompatibel, kann der Typ mit einem erklärenden Hinweis wechseln.

- [Daten und Berechnungen steuern](https://simpleasyty.com/de/simple-db/docs/chart-data/)

- [Diagrammtyp wählen und zuordnen](https://simpleasyty.com/de/simple-db/docs/chart-types/)

## Die Frage präzisieren

Vorschläge verwenden das geladene Ergebnis und dessen Spaltentypen im Diagrammeditor. Sie schreiben kein SQL und senden Datensätze nicht zur Analyse an einen externen KI-Dienst. Die fachliche Bedeutung einer numerischen Spalte können sie nicht feststellen.

Prüfen, ob ein Betrag summiert, eine Bewertung gemittelt und eine Kennung gezählt statt addiert werden soll. SQL-Joins können Datensätze vervielfachen: Count of rows zählt dann die verbundenen Zeilen. Für eindeutige Bestellungen oder Kunden Count distinct auf die Entitätskennung verwenden oder die passende Datengranularität in SQL vorbereiten.

## Wenn kein nützlicher Vorschlag erscheint

Prüfen, ob die Abfrage Zeilen liefert und Datums- sowie Zahlenwerte passende Ergebnistypen besitzen. Echte Datums- und Zahlenwerte zurückgeben; einen Betrag in SQL nicht in eine Währungszeichenfolge umwandeln. Bei Bedarf eine wiederholte Kategorie oder ein Datum aufnehmen und Ergebnisse vermeiden, die nur Kennungen oder Text enthalten.

Data und Chart lassen sich weiterhin manuell konfigurieren. Zu viele Kategorien reduzieren, eine gröbere Datumsperiode wählen oder sehr große Ergebnisse in SQL zusammenfassen. Vorschläge verwenden dieselben Ergebnis- und Diagrammgrenzen wie der Editor.

- [Praktische Beispiele ausprobieren](https://simpleasyty.com/de/simple-db/docs/chart-examples/)
