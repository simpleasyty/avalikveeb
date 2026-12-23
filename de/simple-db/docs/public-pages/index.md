---
url: https://simpleasyty.com/de/simple-db/docs/public-pages/
language: de
---

ZUGRIFF & SICHERHEIT

# Schreibgeschützte Ergebnisse auf öffentlichen Seiten veröffentlichen

Anonymes Lesen ausdrücklich erlauben und die öffentlich lesbaren SQL-Daten gezielt auswählen.

## Vor der Veröffentlichung

Anonymes Lesen ist ab Simple DB 5.0.0 verfügbar. Aktualisieren Sie die Confluence-App und lassen Sie Ihre Administration neue, von Atlassian angeforderte Berechtigungen prüfen. Version 5.0.0 ergänzt eine Berechtigung zur Prüfung von Confluence-Inhaltsrechten; vorhandene Makros werden dadurch nicht automatisch öffentlich.

Confluence-Site, Bereich und veröffentlichte Seite müssen bereits anonymen Zugriff erlauben. Bitten Sie Ihre Confluence-Administration, diesen Zugriff zuerst einzurichten. Simple DB aktiviert keinen öffentlichen Zugriff für Site oder Bereich.

## Ein öffentliches Ergebnis aktivieren und veröffentlichen

Bearbeiten Sie die Confluence-Seite und öffnen Sie den Makroeditor von Simple DB oder Simple DB value. Wählen Sie die Quelle, prüfen Sie das Ergebnis und aktivieren Sie Allow anonymous reading on public pages. Speichern Sie das Makro und veröffentlichen Sie anschließend die Seite. Ein aktuelles Live Doc benötigt keinen separaten Veröffentlichungsschritt.

Unterstützt werden Tabellen, Diagramme, Karten und Metrics-/KPI-Ergebnisse im Simple DB-Makro sowie einzelne Inline-Werte in Simple DB value. Öffentliche Leser erhalten ein schreibgeschütztes Ergebnis; SQL Studio und die Quelltabellen werden ihnen nicht zugänglich gemacht.

- [Ein Seitenmakro konfigurieren](https://simpleasyty.com/de/simple-db/docs/macros/)

## SELECT und feste Parameter verwenden

Öffentliches Lesen verwendet die beim Speichern des Makros autorisierte SELECT-Abfrage und Darstellung mit höchstens 5.000 Ergebniszeilen. Setzen Sie alle benannten Parameter auf Fixed. Context- und Expose-Bindungen sowie SQL-Schreibzugriffe werden in der öffentlichen Ansicht nicht unterstützt.

Zeilen werden beim Lesen abgefragt und nicht als Export eingefroren. Um Änderungen der gespeicherten Abfrage oder Darstellung zu veröffentlichen, speichern Sie das Makro erneut und veröffentlichen Sie die Seite. Das Speichern einer wiederverwendbaren Quellansicht allein aktualisiert die autorisierte öffentliche Darstellung nicht.

## Nur öffentliche Spalten auswählen

Das vollständig ausgewählte Ergebnis ist öffentlich lesbar, einschließlich der in der Darstellung ausgeblendeten Spalten. Begrenzen Sie Spalten und Zeilen mit SELECT und WHERE in SQL. Eine Spalte auszublenden oder einen Anzeigefilter anzuwenden beschränkt den Zugriff auf das geladene Ergebnis nicht. Veröffentlichen Sie keine Quelle, die vertrauliche Felder auswählt.

## Was angemeldete Leser sehen

Seit Simple DB 5.1.0 verhindert die Anmeldung nicht mehr, dass Besucher ohne Read-Zugriff auf die Quelle ein ansonsten autorisiertes öffentliches Ergebnis sehen. Seite und Makro müssen weiterhin alle Voraussetzungen für öffentliches Lesen erfüllen.

- Die öffentliche Ansicht erteilt kein Read, Write oder Admin auf die zugrunde liegenden Datenbankobjekte.

- Private oder zugriffsbeschränkte Seiten und Makros ohne aktiviertes öffentliches Lesen erhalten dadurch keinen Zugriff.

- Der Seiteneditor behält das normale Verhalten für Entwürfe. Ein Schreibfehler wechselt nicht zu einer öffentlichen Abfrage.

| Leser | Ergebnis |
| --- | --- |
| Abgemeldet | Das autorisierte öffentliche Ergebnis, schreibgeschützt. |
| Angemeldet mit Read-Zugriff auf die Quelle | Das normale Quellergebnis mit den bestehenden Rechten des Kontos. |
| Angemeldet ohne Read-Zugriff auf die Quelle | Bei verweigertem Quellzugriff dasselbe autorisierte öffentliche Ergebnis, schreibgeschützt. |

## Zugriff widerrufen und Änderungen veröffentlichen

Jeder öffentliche Lesezugriff prüft, ob die veröffentlichte Seite anonym lesbar ist und der veröffentlichende Autor weiterhin die erforderlichen App- und Quellrechte besitzt. Eingeschränkter Seitenzugriff oder entzogene Autorenrechte stoppen nachfolgende öffentliche Zugriffe. Aktualisieren prüft die Rechte erneut und entfernt das angezeigte öffentliche Ergebnis, wenn es nicht mehr autorisiert ist.

Zum Zurückziehen deaktivieren Sie Allow anonymous reading on public pages und speichern das Makro. Öffentliches Lesen endet sofort, noch vor der Seitenveröffentlichung. Kopierte Makros müssen erneut mit aktiviertem öffentlichen Lesen gespeichert werden. Übernehmen Sie das öffentliche Makro eines anderen Autors, bestätigen Sie vor dem Speichern die erneute Veröffentlichung unter Ihrem Konto. Bereits heruntergeladene Daten lassen sich nicht zurückrufen.

## Die veröffentlichte Seite prüfen

Testen Sie die veröffentlichte Seite abgemeldet und anschließend mit einem angemeldeten Konto ohne Read-Zugriff auf die Quelle. Beide sollten das autorisierte öffentliche Ergebnis schreibgeschützt sehen. Prüfen Sie auch die normale Quellansicht mit einem Konto mit Read. Bei Unterschieden kontrollieren Sie installierte Version, öffentlichen Seitenzugriff und die gespeicherte Freigabe im Makro.

- [Öffentliche Ergebnisse prüfen](https://simpleasyty.com/de/simple-db/docs/troubleshooting/)

- [Versionshinweise zu Simple DB 5.0.0](https://simpleasyty.com/de/changelog/whats-new/#db-v5-0-0)

- [Versionshinweise zu Simple DB 5.1.0](https://simpleasyty.com/de/changelog/whats-new/#db-v5-1-0)
