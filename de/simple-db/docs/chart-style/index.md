---
url: https://simpleasyty.com/de/simple-db/docs/chart-style/
language: de
---

DIAGRAMME

# Diagramme gestalten und lesen

Diagramme mit Titeln, Beschriftungen, Farben, Achsen und Zahlenformaten verständlich machen. Auswirkungen von Legenden, fehlenden Werten und Darstellungsgrenzen kennenlernen.

## Einen klaren Titel vergeben

Style beginnt mit dem Diagrammtitel. Den automatischen Titel behalten, einen eigenen eingeben oder den Titel ausblenden. Ein hilfreicher Titel nennt Kennzahl, Gruppierung und Umfang, etwa Nettoumsatz pro Monat — abgeschlossene Bestellungen. Der Ansichtsname auf dem Tab ist eine getrennte Einstellung.

Style zeigt nur vom gewählten Diagramm unterstützte Optionen. Typ, Stapelung, Form und Orientierung unter Chart ändern. Textänderungen werden beim Verlassen des Felds oder mit Enter übernommen; das Schreiben eines Titels bildet daher einen Undo-Schritt.

## Die Details je Diagramm wählen

Mit den Vorgaben beginnen und die Details einblenden, die den Vergleich erklären.

| Diagramm | Stiloptionen |
| --- | --- |
| Bar | Wertebeschriftungen; Summen über gestapelten Balken; jede Kategorie einfärben. |
| Line | Gerade, glatte oder stufenförmige Kurve; Punkte; Lücken unterbrechen oder verbinden; Wertebeschriftungen; automatische oder bei null beginnende Y-Skala. |
| Area | Gerade oder glatte Kurve; Lücken unterbrechen oder verbinden; weiche oder volle Füllung. |
| Scatter | Kleine, mittlere oder große Punkte; durchscheinende Punkte; automatische oder bei null beginnende Y-Skala. |
| Pie / Donut | Beschriftung mit Wert, Prozent oder Name; voller, halber, Viertel- oder eigener Bogen; Startposition. |
| Donut | Optionale Gesamtsumme in der Mitte. |

## Achsen, Legende und Zahlen

Kartesische Diagramme bieten Achsentitel und Gitternetzlinien. Aussagekräftige Kennzahlnamen und Einheiten verwenden. Die Legende kann rechts, unten oder aus sein; Auto passt sie an die Breite an und blendet sie bei nur einer Serie normalerweise aus.

Number format bietet Automatik, vollständige Zahlen, kompakte Tausender, Währung und Prozent; Dezimalstellen können automatisch oder 0, 1 oder 2 sein. Das Format ändert Beschriftungen, nicht Berechnungen. Die aktuelle DB-Integration verwendet englische Vorgaben und USD für Währungsformate; aus dem Spaltennamen wird keine Geschäftswährung abgeleitet. Die Eignung der Einheiten für die eigenen Daten prüfen.

## Farben einheitlich verwenden

Atlassian, Vivid oder Soft oder eine eigene Palettenfarbe wählen. Einzelne Kategorie- oder Serienfarben für eine feste Bedeutung überschreiben. Eine eigene Ausgangsfarbe ergibt bei einem Wert eine Vollfarbe, bei mehreren Werten abgestufte Farbtöne.

Ein Wert behält seine Farbe, wenn eine andere Serie gefiltert oder ausgeblendet wird. Balken mit Datumsachse verwenden normalerweise eine Kennzahlfarbe; Color each category aktiviert Farben je Beschriftung. Aussagekräftige Namen und Beschriftungen erhalten, damit Farbe nicht der einzige Hinweis ist. Das Diagramm folgt dem hellen oder dunklen App-Design.

## Ein gespeichertes Diagramm erkunden

Diagrammelemente mit der Maus berühren oder fokussieren, um Werte zu prüfen. Bei einer Serienlegende blendet ein Klick die Serie vorübergehend aus oder ein; gestapelte Diagramme werden entsprechend neu gestapelt. Pie- und Donut-Legenden benennen Segmente und bieten dieses Ausblenden nicht.

Diese Prüfaktionen speichern keine neuen Diagrammeinstellungen und ändern keine SQL-Daten. Für dauerhafte Filter, Zuordnungen oder Darstellungen den Editor verwenden. Vorschautabelle und Textzusammenfassung helfen zusätzlich beim Prüfen der Diagrammaussage.

## Die Darstellungshinweise lesen

Der Renderer meldet, wenn er große Ergebnisse vereinfacht. Diese Zeichengrenzen sind von Data → Only top N und einem SQL-LIMIT getrennt.

- Mehr als 12 Serien werden auf die 12 größten reduziert; die übrigen werden als Other zusammengefasst.

- Streudiagramme über 2.000 Beobachtungen zeigen eine gleichmäßig verteilte Stichprobe statt sämtlicher Punkte.

- Pie und Donut unterstützen bis zu vier Ringe. Segmentgrößen von null oder darunter entfallen.

- Gruppierte Balken zeigen keine Wertebeschriftungen. Stattdessen Tooltip und Achsen verwenden.

- Fehlende Werte und die Zahl 0 sind verschieden. Das Unterbrechen oder Verbinden von Lücken ändert die Darstellung fehlender Trendwerte, erfindet aber keine Beobachtungen.

## Mit leeren oder geänderten Ergebnissen umgehen

Keine Zeilen kann bedeuten, dass die Quellabfrage nichts liefert oder Diagrammfilter alle geladenen Zeilen ausschließen. Vor einem Typwechsel Quellergebnis, Parameter und Filter-Chips prüfen.

Needs attention weist auf Zuordnungs- oder Kompatibilitätsprobleme hin, etwa eine entfernte Ergebnisspalte. Den Editor öffnen, die Zuordnung reparieren und die Vorschau prüfen. Ist ein Datum oder Betrag in einem passenden Steuerelement nicht verfügbar, den SQL-Ergebnistyp prüfen und typisierte Daten statt vorformatiertem Text zurückgeben.

- [Spalten zuordnen und reparieren](https://simpleasyty.com/de/simple-db/docs/chart-types/)

- [Diagrammdaten vorbereiten](https://simpleasyty.com/de/simple-db/docs/chart-data/)
