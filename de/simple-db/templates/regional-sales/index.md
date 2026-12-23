---
url: https://simpleasyty.com/de/simple-db/templates/regional-sales/
language: de
---

Simple DB

# Regionaler Umsatz und Umsatzsteuer — Simple DB

Analysieren Sie regionale Umsätze, Produkterlöse und erfasste Umsatzsteuer in einem relationalen Datensatz.

Name in der App: `Regional sales & VAT` · Vorlagenversion: 1.9.1

## Für wen die Vorlage gedacht ist

Vertriebsanalyse und Finanzorganisation

## Die geschäftliche Aufgabe

Regionale Berichte benötigen konsistente Beziehungen zwischen Ländern, Kunden, Produkten und Verkäufen. Das enthaltene SQL aggregiert Beispieldaten ohne manuell kopierte Summen.

## Was Sie tun können

- Umsatz mit Länderzielen vergleichen.

- Produkt- und Monatsumsatzabfragen prüfen.

- Erfasste Steuerwerte analysieren; dies ist kein Steuerberechnungsdienst.

## Enthaltene Tabellen und Datenmodell

- `countries`

- `customers`

- `products`

- `sellings`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `customers``countries`

- `sellings``customers`

- `sellings``products`

**Tabellendefinitionen** 

```sql
CREATE TABLE countries (
  id INT NOT NULL AUTO_INCREMENT,
  code CHAR(2) NOT NULL,
  name VARCHAR(128) NOT NULL,
  vat_rate DECIMAL(5, 2) NOT NULL DEFAULT 0.00,
  sales_goal DECIMAL(14, 2) NOT NULL DEFAULT 0.00,
  currency CHAR(3) NOT NULL DEFAULT 'EUR',
  PRIMARY KEY (id),
  UNIQUE KEY uq_countries_code (code),
  KEY idx_countries_name (name)
)
```

```sql
CREATE TABLE customers (
  id INT NOT NULL AUTO_INCREMENT,
  country_id INT NOT NULL,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_customers_country (country_id),
  KEY idx_customers_name (name)
)
```

```sql
CREATE TABLE products (
  id INT NOT NULL AUTO_INCREMENT,
  sku VARCHAR(64) NOT NULL,
  name VARCHAR(255) NOT NULL,
  unit_price DECIMAL(12, 2) NOT NULL,
  category VARCHAR(128) NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_products_sku (sku),
  KEY idx_products_category (category)
)
```

```sql
CREATE TABLE sellings (
  id INT NOT NULL AUTO_INCREMENT,
  customer_id INT NOT NULL,
  product_id INT NOT NULL,
  quantity INT NOT NULL DEFAULT 1,
  unit_price DECIMAL(12, 2) NOT NULL,
  sold_at DATE NOT NULL,
  PRIMARY KEY (id),
  KEY idx_sellings_customer (customer_id),
  KEY idx_sellings_product (product_id),
  KEY idx_sellings_sold_at (sold_at)
)
```

```sql
CREATE VIEW selling_lines AS
SELECT
  s.id AS selling_id,
  s.sold_at,
  s.quantity,
  s.unit_price,
  ROUND(s.quantity * s.unit_price, 2) AS net_amount,
  c.id AS country_id,
  c.code AS country_code,
  c.name AS country,
  c.vat_rate,
  ROUND(s.quantity * s.unit_price * c.vat_rate / 100, 2) AS vat_amount,
  ROUND(
    s.quantity * s.unit_price * (1 + c.vat_rate / 100),
    2
  ) AS gross_amount,
  cu.id AS customer_id,
  cu.name AS customer_name,
  p.id AS product_id,
  p.sku AS product_sku,
  p.name AS product_name,
  p.category AS product_category
FROM sellings s
JOIN customers cu ON cu.id = s.customer_id
JOIN countries c ON c.id = cu.country_id
JOIN products p ON p.id = s.product_id
```

```sql
CREATE VIEW country_sales_vs_goal AS
SELECT
  c.name AS country,
  c.code AS country_code,
  c.currency,
  c.vat_rate,
  c.sales_goal AS goal,
  COALESCE(
    ROUND(SUM(s.quantity * s.unit_price), 2),
    0
  ) AS actual
FROM countries c
LEFT JOIN customers cu ON cu.country_id = c.id
LEFT JOIN sellings s ON s.customer_id = cu.id
GROUP BY c.id, c.name, c.code, c.currency, c.vat_rate, c.sales_goal
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `selling_lines` · SQL-Ansicht

Ergebnisdarstellung: Karten, Tabelle

- `country_sales_vs_goal` · SQL-Ansicht

Ergebnisdarstellung: Kennzahlen

- `sales_vs_goal_by_country` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen

- `vat_collected_by_country` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `top_products` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `recent_sellings` · Gespeicherte Abfrage

Ergebnisdarstellung: Karten

- `total_net_revenue_2026` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Inline-Wert

- `sales_by_cuatrimestre` · Gespeicherte Abfrage

Ergebnisdarstellung: Diagramm

- `sales_by_month` · Gespeicherte Abfrage

Ergebnisdarstellung: Diagramm, Kennzahlen

- `sales_by_quarter` · Gespeicherte Abfrage

Ergebnisdarstellung: Diagramm

- `monthly_sales_by_country` · Gespeicherte Abfrage

Ergebnisdarstellung: Diagramm

- `sales_by_category` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `sales_vs_goal_by_country`

```sql
SELECT
  c.name AS country,
  COALESCE(ROUND(SUM(s.quantity * s.unit_price), 2), 0) AS actual,
  c.sales_goal AS goal
FROM countries c
LEFT JOIN customers cu ON cu.country_id = c.id
LEFT JOIN sellings s ON s.customer_id = cu.id
GROUP BY c.id, c.name, c.sales_goal
ORDER BY c.name
```

### `vat_collected_by_country`

```sql
SELECT
  c.name AS country,
  c.code AS country_code,
  ROUND(SUM(s.quantity * s.unit_price * c.vat_rate / 100), 2) AS vat_collected,
  ROUND(SUM(s.quantity * s.unit_price), 2) AS net_revenue,
  ROUND(SUM(s.quantity * s.unit_price * (1 + c.vat_rate / 100)), 2) AS gross_revenue
FROM sellings s
JOIN customers cu ON cu.id = s.customer_id
JOIN countries c ON c.id = cu.country_id
GROUP BY c.id, c.name, c.code
ORDER BY vat_collected DESC
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO countries (id, code, name, vat_rate, sales_goal, currency) VALUES
  (1, 'ES', 'Spain', 21.00, 125000.00, 'EUR'),
  (2, 'FR', 'France', 20.00, 120000.00, 'EUR'),
  (3, 'DE', 'Germany', 19.00, 180000.00, 'EUR'),
  (4, 'PT', 'Portugal', 23.00, 58000.00, 'EUR'),
  (5, 'NL', 'Netherlands', 21.00, 100000.00, 'EUR')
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
