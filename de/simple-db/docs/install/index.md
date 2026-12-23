---
url: https://simpleasyty.com/de/simple-db/docs/install/
language: de
---

ERSTE SCHRITTE

# Simple DB for Confluence installieren

Installieren Sie Simple DB über den Atlassian Marketplace und öffnen Sie den SQL-Arbeitsbereich.

## Vorbereitung

Sie benötigen eine Confluence-Cloud-Site und einen Administrator mit Berechtigung zur App-Installation. Diese Anleitung gilt für Simple DB for Confluence; eine Jira-Installation besitzt eine separate Datenbank.

INSTALLATION STARTEN

## App im Marketplace öffnen — Simple DB for Confluence

Installieren Sie Simple DB über den Atlassian Marketplace und öffnen Sie den SQL-Arbeitsbereich.

[Im Atlassian Marketplace ansehen](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

## Installation abschließen

- 1

### Site auswählen

Öffnen Sie Simple DB for Confluence im Marketplace, wählen Sie Get it now und anschließend die gewünschte Confluence-Site.

- 2

### Prüfen und installieren

Prüfen Sie die angeforderten Berechtigungen und bestätigen Sie Atlassians Installation. Warten Sie auf die Bestätigung. Die Installation gewährt nicht allen Benutzern Zugriff auf sämtliche Datenbankobjekte.

- 3

### Simple DB öffnen

Öffnen Sie in Confluence Apps → Simple DB. Erstellen Sie Tabellen und Abfragen in SQL Studio oder beginnen Sie mit einer Vorlage. Prüfen Sie vor der Freigabe den Objektzugriff.

- 4

### Für öffentliches Lesen aktualisieren

Öffentliches Lesen beginnt mit Simple DB 5.0.0; verwenden Sie für das korrigierte Verhalten angemeldeter Leser 5.1.0 oder neuer. Version 5.0.0 ergänzt read:content.permission:confluence zur Prüfung von Seitenrechten. Bitten Sie Ihre Confluence-Administration, von Atlassian angeforderte neue Update-Berechtigungen zu prüfen und zu genehmigen. Das Update aktiviert keinen öffentlichen Zugriff auf Site, Bereich oder vorhandene Makros.
