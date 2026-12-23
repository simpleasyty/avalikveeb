---
url: https://simpleasyty.com/de/guides/publish-sql-results-on-public-pages/
language: de
---

Simple DB

# SQL-Ergebnisse auf öffentlichen Confluence-Seiten teilen

Ein öffentliches Dashboard veröffentlicht ausgewählte Daten bewusst. Beginnen Sie mit unverfänglichen Beispieldaten und prüfen Sie jede ausgewählte Zeile und Spalte vor dem Einsatz operativer Daten. Ausgeblendete Felder bleiben Teil eines öffentlichen Ergebnisses.

Vertiefen  25 Min. zum Ausprobieren

## Ihr Ergebnis

Ein schreibgeschütztes Beispiel auf einer anonym lesbaren Seite mit geprüfter Quellautorisierung und Besucherdarstellung.

## Bevor Sie beginnen

- Simple DB ab 5.0.0 für öffentliches Lesen, ab 5.1.0 für das korrigierte Verhalten angemeldeter Besucher.

- Anonymer Lesezugriff auf Site, Bereich und Seite sowie ein zum Quellenlesen berechtigter veröffentlichender Autor.

## Praxisbeispiel

Ein SELECT mit ausschließlich bewusst öffentlichen Werten

```sql
SELECT 'Operational update' AS title,
       11 AS approved_controls,
       12 AS required_controls;
```

1

## Öffentliche Daten bewusst auswählen

Prüfen Sie alle ausgewählten Zeilen und Spalten, auch ausgeblendete Felder. Verwenden Sie explizite Spalten und feste Parameter. Öffentliches Lesen unterstützt SELECT mit bis zu 5.000 Ergebniszeilen; eine enge Zusammenfassung lässt sich leichter prüfen.

2

## Den Seitenzugriff vorbereiten

Prüfen Sie anonymen Zugriff auf Site-, Bereichs- und Seitenebene. Öffnen Sie zuerst die Seite selbst abgemeldet. Die Makrooption veröffentlicht keine private Confluence-Seite und schaltet private Quellseiten nicht automatisch frei.

3

## Ein autorisiertes Makro speichern

Speichern Sie die Beispielabfrage und wählen Sie sie mit einer Darstellung im Simple-DB-Makro. Aktivieren Sie Allow anonymous reading on public pages, speichern Sie und veröffentlichen Sie die Seite. Bestehende normale Makros bleiben ohne ausdrückliche Aktivierung privat.

4

## Zwei Besucherwege testen

Testen Sie abgemeldet und mit einem angemeldeten Konto ohne Quell-Read. Ab 5.1.0 kann dieses Konto dasselbe separat autorisierte öffentliche Ergebnis sehen. Benutzer mit Quell-Read behalten normale Ergebnisse und Rechte.

5

## Die Veröffentlichungsgrenze prüfen

Öffentliche Leser sollen die bewusst ausgewählte vollständige Ergebnismenge schreibgeschützt erhalten. App- und Quellberechtigungen des veröffentlichenden Autors werden weiterhin geprüft. Öffentliches Lesen vergibt keine Rechte auf Datenbankobjekte.

6

## Änderungen und Rücknahme planen

Prüfen Sie neues SQL, Parameter und Quellrechte vor einer neuen öffentlichen Version. Zum Zurücknehmen deaktivieren Sie öffentliches Lesen und veröffentlichen erneut oder entfernen passenden anonymen Seitenzugriff. Testen Sie abgemeldet; ein verstecktes Steuerelement widerruft keine Datenfreigabe.

## Ergebnis überprüfen

- Seite und Beispielmakro laden abgemeldet.

- Ein angemeldeter Besucher ohne Quell-Read sieht ab 5.1.0 das autorisierte schreibgeschützte Ergebnis.

- Nach Deaktivierung und Veröffentlichung sind öffentliche Makrodaten blockiert; ausgeblendete Spalten wurden nicht als privat behandelt.

## Wenn etwas nicht wie erwartet aussieht

### Die Seite ist sichtbar, das Makro nicht

Prüfen Sie gespeicherte öffentliche Option, feste Parameter sowie aktuelle App- und Quellrechte des veröffentlichenden Autors.

### Nach der Anmeldung erscheint ein Quellrechtefehler

Prüfen Sie die installierte Version, aktualisieren Sie auf mindestens 5.1.0 und kontrollieren Sie öffentliche Option und anonymen Seitenzugriff erneut.

## In der Dokumentation weiterlesen

- [Öffentliches Lesen](https://simpleasyty.com/de/simple-db/docs/public-pages/)

- [Quellzugriff](https://simpleasyty.com/de/simple-db/docs/access-control/)

- [Makrokonfiguration](https://simpleasyty.com/de/simple-db/docs/macros/)

- [Update-Berechtigungen](https://simpleasyty.com/de/simple-db/docs/install/)

## Fragen zu diesem Workflow

**Bleiben ausgeblendete Spalten privat?** 

Nein. Das ganze ausgewählte Ergebnis ist öffentlich, auch ausgeblendete Spalten. Entfernen Sie private Felder aus der SQL-Auswahl selbst.
