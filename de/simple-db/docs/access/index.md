---
url: https://simpleasyty.com/de/simple-db/docs/access/
language: de
---

ZUGRIFF & SICHERHEIT

# Zugriff und Freigabe

Prüfen Sie App-Zugriff und Objekteinschränkungen, bevor Sie Simple DB-Daten teilen.

## Zugriff auf die App

Site-Administratoren legen unter Administration fest, wer die App öffnen und verwenden darf. Der Zugriff kann für alle oder für Mitglieder ausgewählter Gruppen gelten. Wenn Sie den Arbeitsbereich nicht öffnen können, bitten Sie Ihre Site-Administration, diese Einstellung zu prüfen.

## Einschränkungen je Objekt

Tabellen, Ansichten und gespeicherte Abfragen haben eigene Zugriffsregeln. Öffnen Sie die Objekteigenschaften und wechseln Sie zu Restrictions. Erteilen Sie Benutzern, Gruppen oder allen den passenden Zugriff.

Read erlaubt das Anzeigen, Write umfasst das Lesen und Ändern von Daten und Admin zusätzlich das Verwalten der Objekteinschränkungen. Zum Ändern der Einschränkungen benötigen Sie Admin für das Objekt.

## Benötigte Daten einer Abfrage freigeben

Prüfen Sie den Zugriff auf die gespeicherte Abfrage und auf die Tabellen oder Ansichten, die sie liest. Die Abfrage allein freizugeben reicht bei unzugänglichen Datenquellen nicht aus. Testen Sie den gesamten Ablauf mit einer Person aus der vorgesehenen Zielgruppe.

## Wenn etwas fehlt

Prüfen Sie, ob Sie die richtige Produktinstallation und den richtigen Projektfilter geöffnet haben. Bitten Sie dann die Objektadministration, Restrictions zu prüfen. Prüfen Sie bei Einbettungen auch den Zugriff auf die Seite oder den Vorgang und ob die Quelle noch existiert.

## Öffentliche Ergebnisse und Quellrechte

Ab Simple DB 5.0.0 kann ein Autor ein schreibgeschütztes Ergebnis ausdrücklich auf einer anonym lesbaren Confluence-Seite veröffentlichen. Seit 5.1.0 kann auch ein angemeldeter Besucher mit verweigertem Quellzugriff dieses autorisierte öffentliche Ergebnis sehen. App- und Quellrechte des Autors werden erneut geprüft; Besucher erhalten weder Rechte auf die zugrunde liegenden Objekte noch Zugang zu SQL Studio.

- [Ein öffentliches Ergebnis veröffentlichen](https://simpleasyty.com/de/simple-db/docs/public-pages/)
