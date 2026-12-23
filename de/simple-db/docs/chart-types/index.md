---
url: https://simpleasyty.com/de/simple-db/docs/chart-types/
language: de
---

DIAGRAMME

# Diagrammtypen und Spaltenzuordnung

Zwischen zehn Darstellungen wählen, die Dateneignung prüfen und Achsen, Werte, Aufteilungen oder Ringe zuordnen. Auto und gezielte Korrekturen bei der Ergebnisgestaltung nutzen.

## Den Typ zur Frage wählen

Die Registerkarte Chart listet passende Darstellungen und erklärt, was andere Typen benötigen. Eine Korrekturkarte kann eine konkrete Datenänderung anbieten, damit ein Diagramm passt. Diese Korrektur prüfen und gezielt wählen.

| Darstellung | Geeignet für | Benötigte Daten |
| --- | --- | --- |
| Bar | Summen vergleichen oder Kategorien ordnen | Eine Kategorie oder Periode und ein Wert. |
| Grouped bar | Kennzahlen oder Unterkategorien nebeneinander vergleichen | Mehrere Werte oder Kategorieaufteilung mit einem Wert. |
| Stacked bar | Gesamtsumme und ihre Bestandteile zeigen | Äußere Gruppe, Kategorieaufteilung und ein additiver Wert. |
| 100% stacked bar | Zusammensetzung unabhängig von der Gesamtgröße vergleichen | Aufteilung und additiver Wert ohne negative Beträge. |
| Line | Messwerte über Zeit oder geordnete Werte verfolgen | Geordnete Achse und numerische Werte; optionale Aufteilung. |
| Area | Größe eines geordneten Trends hervorheben | Geordnete Achse und numerische Werte. |
| Stacked area | Additive Gesamtsumme und Teile im Zeitverlauf verfolgen | Geordnete Gruppe, Kategorieaufteilung und ein additiver Wert. |
| Scatter | Beziehung zwischen zwei Messwerten untersuchen | Einzelzeilen mit numerischem X und Y; optionale Kategorieaufteilung. |
| Pie | Relative Anteile diskreter Beschriftungen zeigen | Segmentbeschriftungen und nicht negative Größen. |
| Donut | Anteile mit optionaler Mittensumme zeigen | Daten wie bei Pie; optionale konzentrische Ringe. |

## Auto und eine ausdrückliche Auswahl

Auto wählt beim Ändern der Daten eine passende Darstellung. Ein gewählter Diagrammtyp oder Vorschlag ist eine ausdrückliche Entscheidung. Ein gespeichertes Diagramm öffnet mit seinem gewählten Typ und wird nicht durch Auto ersetzt.

Die Wahl bleibt erhalten, solange sie kompatibel ist. Eine spätere Datenänderung kann mit erklärendem Hinweis einen anderen Typ erfordern oder einen Entwurf hinterlassen, der eine Zuordnung benötigt. Zu Auto zurückkehren, wenn die Auswahl wieder den Daten folgen soll. Undo macht auch Typänderungen rückgängig.

## Achsen und Serien

Bei Balken-, Linien- und Flächendiagrammen X axis aus Gruppen- oder Periodenbeschriftungen, Y axis aus numerischen Kennzahlen und optional Split by aus einer Kategorie wählen. Mehrere Y-Werte ohne Aufteilung werden zu getrennten Serien. Bei einer Aufteilung die kompatible Anordnung mit einem Wert verwenden.

Orientation liegt bei Bar, Line und Area auf der Registerkarte Chart. Horizontale Balken helfen bei langen Kategorienamen. Line und Area benötigen eine geordnete Achse; eine beliebige Namensliste lässt sich besser mit Balken vergleichen. Gestapelte Diagramme brauchen sinnvoll addierbare Werte.

## Scatter erhält einzelne Beobachtungen

Eine numerische X axis und Y axis zuordnen. Split by kann passende Kategorien unterscheiden. Scatter verwendet Einzelzeilen; Zusammenfassungsgruppen entfernen, wenn jeder Punkt eine ursprüngliche Beobachtung darstellen soll.

Beispielsweise Menge und Betrag einer Bestellung gegenüberstellen. Eine sichtbare Beziehung hilft bei der Erkundung, beweist aber keine Ursache. Point size unter Style verändert die gezeichnete Punktgröße; diese Version bietet keine datenabhängige Blasengröße.

## Segmente, Größe und Ringe

Bei Pie und Donut Slices einer Kategorie oder diskreten Datumsperiode und Size dem numerischen Wert zuordnen. Rings kann eine zweite Kategorie in konzentrische Ringe aufteilen. Mehrere Größenkennzahlen ohne Aufteilung können ebenfalls getrennte Ringe bilden, höchstens vier.

Pie und Donut zeichnen positive Segmentgrößen: Null und negative Werte erzeugen keine Segmente. Für negative Salden ein Balken- oder Liniendiagramm verwenden. Auch bei technisch passender Form prüfen, ob der Größenvergleich als Anteil fachlich sinnvoll ist; ein Kreisdiagramm unverbundener Durchschnitte ergibt selten ein nützliches Ganzes.

## Wenn eine Spalte umbenannt oder entfernt wird

Gespeicherte Diagramme verweisen auf Ergebnisspaltennamen. Ein geänderter SQL-Alias oder ein entferntes Feld kann Needs attention auslösen. Im Editor werden die fehlende Spalte und ihre Verwendungen angezeigt.

Replace with… bietet Spalten gleicher Art an und kennzeichnet wahrscheinliche Treffer. Einen Ersatz ausdrücklich wählen oder, sofern angeboten, Remove from chart verwenden. Beides geschieht nicht automatisch. Die Änderung ist rückgängig machbar; reparierte Vorschau prüfen, Apply wählen und die Ansicht speichern. Stabile SQL-Aliase erhalten gespeicherte Diagramme.

- [Diagrammdaten und Berechnungen](https://simpleasyty.com/de/simple-db/docs/chart-data/)

- [Diagramme gestalten und lesen](https://simpleasyty.com/de/simple-db/docs/chart-style/)
