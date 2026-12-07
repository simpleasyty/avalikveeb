---
url: https://simpleasyty.com/de/simple-db/docs/manage-objects/
language: de
---

SQL STUDIO & KATALOG

# Datenbankobjekte duplizieren, umbenennen und entfernen

Tabellen, Views und gespeicherte Abfragen über den Objektbrowser verwalten.

## Gezielt duplizieren

Im Objektmenü Duplicate… wählen und einen neuen Namen vergeben. Tabellen können als Structure only oder Structure + data kopiert werden. Eine duplizierte SQL-View verweist weiterhin auf ihre Quelltabellen und ist kein Zeilensnapshot. Eine Abfragekopie übernimmt SQL und Beschreibung, aber keine Zugriffsfreigaben. Restrictions des neuen Objekts prüfen.

## Umbenennen und neu verbinden

Rename… im Objektmenü verwenden und den neuen Namen prüfen. SQL-Verweise und Einbettungen können vom ursprünglichen Objekt oder Namen abhängen. Betroffene Abfragen und Makros danach prüfen, statt eine automatische Anpassung aller Abhängigkeiten anzunehmen.

## Bewusst löschen

Je Objekttyp gibt es Delete table, Delete view oder Delete query. Über die Objektauswahl lassen sich unterstützte Sammellöschungen in Processes ausführen. Tabellen löschen entfernt ihre Daten; eine Projektverknüpfung entfernen ändert nur die Organisation. Vorher Abhängigkeiten und Bestätigungstext prüfen.

## Fehlende Makroquelle ersetzen

Nach Entfernen einer Quelle zeigt das Makro Data source missing. Einstellungen öffnen und eine verfügbare Quelle wählen. Anzeige- und Parametereinstellungen bleiben soweit möglich erhalten; die neue Quelle muss passende Felder liefern. Neuverbinden stellt gelöschte Datenbankzeilen nicht wieder her.
