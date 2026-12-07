---
url: https://simpleasyty.com/de/simple-db/docs/public-pages/
language: de
---

ZUGRIFF & SICHERHEIT

# Schreibgeschützte Ergebnisse auf öffentlichen Seiten veröffentlichen

Anonymes Lesen ausdrücklich erlauben und die öffentlich lesbaren SQL-Daten gezielt auswählen.

## Öffentliches Ergebnis ausdrücklich aktivieren

Im Confluence-Editor von Simple DB oder Simple DB value Allow anonymous reading on public pages aktivieren und das Makro speichern. Die veröffentlichte Confluence-Seite muss selbst anonym zugänglich sein. Ohne diese Freigabe gelten normale Leserrechte; SQL Studio wird dadurch nicht öffentlich.

## SELECT und feste Parameter verwenden

Öffentliches Lesen veröffentlicht eine vorbereitete SELECT-Abfrage mit festen Parametern für genau dieses Makro. Leserparameter und Schreibzugriffe sind nicht unterstützt. Abfrage und Darstellung werden beim Speichern festgehalten; spätere Änderungen erneut über das Makro veröffentlichen. Datenbankzeilen werden beim Lesen abgefragt und nicht als Export eingefroren.

## Nur öffentliche Spalten auswählen

Das vollständig ausgewählte Ergebnis ist öffentlich lesbar, auch in der Darstellung versteckte Spalten. Felder und Zeilen über SELECT und WHERE begrenzen. Eine Spalte oder Filterleiste auszublenden ist keine Sicherheitsgrenze. Keine Quelle veröffentlichen, die vertrauliche Felder auswählt.

## Prüfungen und Widerruf

Öffentliche Lesezugriffe prüfen App- und Quellrechte des veröffentlichenden Autors sowie den anonymen Seitenzugriff erneut. Werden diese Rechte entzogen, endet der delegierte Zugriff. Zum Zurückziehen anonymes Lesen deaktivieren und Makro speichern oder den Seitenzugriff einschränken. Die veröffentlichte Seite abgemeldet testen.
