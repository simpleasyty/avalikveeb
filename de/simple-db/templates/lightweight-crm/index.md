---
url: https://simpleasyty.com/de/simple-db/templates/lightweight-crm/
language: de
---

Simple DB

# Kompaktes CRM — Simple DB

Verwalten Sie Unternehmen, Kontakte und Verkaufschancen gemeinsam und nutzen Sie SQL für Pipeline-Berichte.

Name in der App: `Lightweight CRM` · Vorlagenversion: 2.3.1

## Für wen die Vorlage gedacht ist

Vertriebsorganisation und Account-Teams

## Die geschäftliche Aufgabe

Eine Liste von Verkaufschancen verliert ihren Zusammenhang, wenn Kundendaten, Kontakte und Prognosen in getrennten Tabellen stehen. Dieses Modell verbindet Verkaufschancen und Kontakte mit Unternehmen.

## Was Sie tun können

- Offene Verkaufschancen nach Phase und Verantwortlichem prüfen.

- Mit der enthaltenen Abfrage die Unternehmens-Pipeline mit einem Ziel vergleichen.

- Dieselben Datensätze in Tabellen-, Karten- und Kennzahlenansichten verwenden.

## Enthaltene Tabellen und Datenmodell

- `accounts`

- `contacts`

- `deals`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `contacts``accounts`

- `deals``accounts`

**Tabellendefinitionen** 

```sql
CREATE TABLE accounts (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  industry VARCHAR(128) NULL,
  website VARCHAR(255) NULL,
  pipeline_quota DECIMAL(12, 2) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_accounts_name (name)
)
```

```sql
CREATE TABLE contacts (
  id INT NOT NULL AUTO_INCREMENT,
  account_id INT NOT NULL,
  full_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NULL,
  title VARCHAR(128) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_contacts_account (account_id),
  KEY idx_contacts_email (email)
)
```

```sql
CREATE TABLE deals (
  id INT NOT NULL AUTO_INCREMENT,
  account_id INT NOT NULL,
  name VARCHAR(255) NOT NULL,
  stage VARCHAR(32) NOT NULL DEFAULT 'Lead',
  amount DECIMAL(12, 2) NULL,
  owner_name VARCHAR(255) NULL,
  close_date DATE NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_deals_account (account_id),
  KEY idx_deals_stage (stage)
)
```

```sql
CREATE VIEW open_deals AS
SELECT d.id, d.name, d.stage, d.amount, d.owner_name, d.close_date, a.name AS account_name
FROM deals d
JOIN accounts a ON a.id = d.account_id
WHERE d.stage NOT IN ('Won', 'Lost')
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `open_deals` · SQL-Ansicht

Ergebnisdarstellung: Karten

- `pipeline_by_stage` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `won_by_month` · Gespeicherte Abfrage

Ergebnisdarstellung: Diagramm, Kennzahlen

- `deals_by_owner` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `pipeline_vs_quota` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen

- `pipeline_open_total` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Inline-Wert

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `pipeline_by_stage`

```sql
SELECT stage, COUNT(*) AS deal_count, COALESCE(SUM(amount), 0) AS total_amount
FROM deals
GROUP BY stage
ORDER BY FIELD(stage, 'Lead', 'Qualified', 'Proposal', 'Negotiation', 'Won', 'Lost')
```

### `won_by_month`

```sql
SELECT
  DATE_FORMAT(close_date, '%Y-%m') AS month,
  COALESCE(SUM(amount), 0) AS won_amount,
  COUNT(*) AS won_deals
FROM deals
WHERE stage = 'Won' AND close_date IS NOT NULL
GROUP BY DATE_FORMAT(close_date, '%Y-%m')
ORDER BY month
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO accounts (id, name, industry, website, pipeline_quota) VALUES
  (1, 'Northwind Labs', 'Technology', 'https://northwind.example', 80000.00),
  (2, 'Contoso Health', 'Healthcare', 'https://contoso.example', 180000.00),
  (3, 'Adventure Works', 'Manufacturing', 'https://adventure.example', 60000.00),
  (4, 'Fabrikam Retail', 'Retail', 'https://fabrikam.example', 90000.00),
  (5, 'Litware Finance', 'Financial Services', 'https://litware.example', 200000.00),
  (6, 'Tailspin Logistics', 'Logistics', 'https://tailspin.example', 75000.00),
  (7, 'Wingtip Energy', 'Energy', 'https://wingtip.example', 110000.00)
```

## Diese Vorlage installieren

- Bitten Sie einen Confluence-Cloud-Administrator, Simple DB aus dem Marketplace zu installieren.

- Öffnen Sie Apps → Simple DB → Templates, suchen Sie nach dem ursprünglichen Katalognamen und prüfen Sie die enthaltenen Objekte.

- Wählen Sie Install, prüfen Sie Projekt, Namenspräfix und Beispieldatenoptionen und bestätigen Sie. Öffnen Sie die installierten Objekte in Studio.

- Passen Sie Beispieldaten und Abfragen an. Prüfen Sie vor Aktualisierung oder Ersetzung die Auswirkungen und sichern Sie benötigte Daten.

## Speicherung und Zugriff

Relationale Daten verwenden Atlassian Forge SQL; unterstützende Konfiguration verwendet Forge KVS. Zugriff hängt von App-, Objekt- und Seitenrechten ab. Confluence- und Jira-Installationen haben getrennte Datenbanken. Prüfen Sie Speicherungs-, Aufbewahrungs- und Zugriffsdokumentation vor dem Einsatz operativer Daten.

## Weiterführende Dokumentation

- [Vorlagen verwenden](https://simpleasyty.com/de/simple-db/docs/templates/)

- [Benannte SQL-Parameter verwenden](https://simpleasyty.com/de/simple-db/docs/sql-parameters/)

- [Zugriff und Freigabe](https://simpleasyty.com/de/simple-db/docs/access/)

- [Datenresidenz](https://simpleasyty.com/de/simple-db/docs/data-residency/)

- [Speicherung in Forge](https://simpleasyty.com/de/simple-db/docs/forge-storage/)

## Simple DB

[Im Atlassian Marketplace ansehen](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Marketplace-Rezensionen lesen oder schreiben](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

Feedback aller Nutzer ist willkommen. Rezensionen sind freiwillig und weder an Support noch an Belohnungen gebunden.

[Support kontaktieren oder Feedback geben](https://simpleasyty.com/de/support/)
