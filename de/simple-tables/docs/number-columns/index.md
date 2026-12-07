---
url: https://simpleasyty.com/de/simple-tables/docs/number-columns/
language: de
---

SPALTEN KONFIGURIEREN

# Zahlenspalten

Verwenden Sie Zahl für Beträge, Mengen und Kennzahlen. Anzeigeformat, Dezimalstellen und ein optionaler Fortschrittsbalken lassen sich wählen; der Zahlenwert bleibt für Berechnungen verfügbar.

In Aktion erleben

Öffentliche Demo auf Englisch · Keine Anmeldung erforderlich

[Live-Beispiel ausprobieren](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134807553)[Alle Demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## Zahlenspalte einrichten

Wählen Sie Zahl für Beträge, Mengen oder Messwerte. Das Format ändert die Anzeige, während der Wert für Berechnungen erhalten bleibt.

- 1

Bearbeiten Sie das Simple Table-Makro und öffnen Sie Spalten.

- 2

Wählen Sie die Spalte und unter Anzeige → Datentyp die Option Zahl.

- 3

Wählen Sie unter Zahlenformat das Format und die Dezimalstellen. Prüfen Sie vor dem Speichern die Vorschau.

Beispiel

Beispiel: Eine Spalte mit Preisen kann als Währung angezeigt werden. Der Wert 1234,5 wird im Format USD etwa als $1,234.50 angezeigt; die zugrunde liegende Zahl bleibt 1234,5.

## Zahlenformate

Dies sind Anzeigeformate desselben Datentyps Zahl:

### Standard

Ohne Tausendertrennzeichen; zeigt höchstens die gewählte Zahl an Dezimalstellen ohne überflüssige Nullen.

`1234567.89`

### Dezimal

Fügt Trennzeichen nach der Browser-Sprache hinzu und zeigt genau die gewählten Dezimalstellen.

`1,234,567.89`

### Kompakt

Kürzt große Werte, zum Beispiel 1,23 Mrd. Die Einstellung begrenzt die Dezimalstellen.

`1.23M`

### Währung

Zeigt Währungssymbol oder -code gemäß Browser-Sprache und gewählter Währung.

`$1,234.50`

### Prozent

Zeigt ein Prozentzeichen. Werte liegen auf einer Skala von 0 bis 100: Aus 75 wird 75 %.

`75%`

## Dezimalstellen

Wählen Sie 0–10 Dezimalstellen; der Editor beginnt mit 2. Standard und Kompakt können abschließende Nullen weglassen. Dezimal, Währung und Prozent zeigen die gewählte Anzahl an Dezimalstellen.

## Währungen

Im Währungsformat stehen USD, EUR, GBP, JPY, CAD, AUD, CHF und CNY zur Auswahl. Anfangs ist USD gewählt. Die Browser-Sprache bestimmt Trennzeichen und Position des Symbols; der Betrag wird nicht in eine andere Währung umgerechnet.

## Prozent-Fortschrittsbalken

Aktivieren Sie Fortschrittsbalken anzeigen beim Format Prozent. Die Zahl bleibt neben dem Balken sichtbar.

| Wert | Anzeige in der Tabelle | Anzeige des Balkens |
| --- | --- | --- |
| -10 | -10 % | Leer: Der Wert liegt unter 0. |
| 25 | 25 % | Ein Viertel des Balkens. |
| 75 | 75 % | Drei Viertel des Balkens. |
| 120 | 120 % | Voll: Der Wert liegt über 100. |

Die Beispiele verwenden 0 Dezimalstellen. Bei 2 Dezimalstellen erscheinen die Werte als 25,00 %, 75,00 % usw.

## Farben für den Balken

Wählen Sie eine Farbe für alle Fortschrittsbalken oder lassen Sie den Wert zwischen Rot, Gelb und Grün entscheiden. Nur der Balken ändert seine Farbe; der Prozentwert bleibt sichtbar.

### Einheitliche Farbe

Wählen Sie eine Farbe aus der Confluence-Palette oder übernehmen Sie die Akzentfarbe des Tabellenthemas.

### Wertabhängige Farben

Rot, Gelb und Grün werden anhand zweier Schwellen eingesetzt. Der mittlere Bereich ist immer gelb.

### Höher ist besser

Niedrige Werte sind rot, hohe Werte grün.

### Niedriger ist besser

Niedrige Werte sind grün, hohe Werte rot.

## Schwellen festlegen

Die Standardwerte sind 33 und 67. Geben Sie Werte zwischen 0 und 100 ein; die untere Schwelle muss kleiner als die obere sein. Werte bis einschließlich der unteren Schwelle erhalten die niedrige Farbe, Werte ab der oberen Schwelle die hohe. Dazwischen ist der Balken gelb.

WEITERFÜHRENDE EMPFEHLUNGEN

## Zahlen verwenden

Ergänzen Sie Berechnungen, Filter oder Gruppenzusammenfassungen.

[**Berechnete Spalten** Erstellen Sie neue Werte aus Feldern und Formeln, ohne die Quelldaten zu ändern.](https://simpleasyty.com/de/simple-tables/docs/calculated-column/)[**Filter** Legen Sie fest, welche Zeilen in der Ansicht enthalten sind.](https://simpleasyty.com/de/simple-tables/docs/filters/)[**Spaltenaggregationen** Zeigen Sie Summen, Anzahlen und andere Zusammenfassungen für gruppierte Daten.](https://simpleasyty.com/de/simple-tables/docs/column-aggregation/)
