---
url: https://simpleasyty.com/de/simple-db/docs/access-control/
language: de
---

ZUGRIFF & SICHERHEIT

# Zugriff auf Datenbankobjekte verwalten

Steuern Sie, wer Tabellen, Views, Abfragen und Projekte lesen und ändern darf.

## App-Zugriff

Simple DB verwendet die App-Zugriffsbeschränkung der Site, um festzulegen, wer die App öffnen darf. Administrator:innen können die Zugriffsbeschränkungen und zugelassenen Personen oder Gruppen prüfen.

## Zugriff auf einzelne Objekte

Datenbankobjekte besitzen eigene Zugriffsrichtlinien. Gewähren Sie den passenden Personen oder Gruppen Lese- oder Schreibzugriff und prüfen Sie diese Richtlinien, wenn Sie ein Makro oder Projekt mit einem größeren Publikum teilen.

## Zugriff vor Veröffentlichung prüfen

Die normale Makroansicht liest ihre Quelle mit den Rechten des aktuellen Lesers. Ein ausdrücklich aktiviertes öffentliches Ergebnis auf einer anonym lesbaren Seite ist eine separate schreibgeschützte Veröffentlichung. Seit Simple DB 5.1.0 kann auch ein angemeldeter Besucher mit verweigertem Quellzugriff dieses autorisierte öffentliche Ergebnis sehen, ohne Quellrechte zu erhalten. Testen Sie Einbettungen mit den vorgesehenen Lesekonten.

- [Voraussetzungen für öffentliches Lesen](https://simpleasyty.com/de/simple-db/docs/public-pages/)

## Projekte ordnen; Richtlinien erteilen Zugriff

Projekte helfen, zusammengehörige Objekte im Katalog zu finden. Projektverknüpfungen ersetzen nicht die Zugriffsrichtlinie jeder Tabelle, View oder Abfrage.
