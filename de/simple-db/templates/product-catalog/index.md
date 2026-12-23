---
url: https://simpleasyty.com/de/simple-db/templates/product-catalog/
language: de
---

Simple DB

# Produktkatalog — Simple DB

Pflegen Sie Produkte und Preislisten mit Abfragen für aktive Artikel und Kategorien.

Name in der App: `Product catalog` · Vorlagenversion: 1.9.0

## Für wen die Vorlage gedacht ist

Produktorganisation und kaufmännische Teams

## Die geschäftliche Aufgabe

Wiederholte Produktdetails in Preislisten führen zu Abweichungen. Dieses Modell trennt die Produktidentität von den zugehörigen Preislisteneinträgen.

## Was Sie tun können

- Aktive Produkte durchsuchen.

- Preise nach Kategorie prüfen.

- Einen Produktdatensatz für mehrere Preislisteneinträge verwenden.

## Enthaltene Tabellen und Datenmodell

- `products`

- `price_list_items`

Dies sind logische Beziehungen für die Vorlagenabfragen. Forge SQL erzwingt keine Fremdschlüssel.

- `price_list_items``products`

**Tabellendefinitionen** 

```sql
CREATE TABLE products (
  id INT NOT NULL AUTO_INCREMENT,
  sku VARCHAR(64) NOT NULL,
  name VARCHAR(255) NOT NULL,
  category VARCHAR(128) NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Active',
  description VARCHAR(1024) NULL,
  cost DECIMAL(12, 2) NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uq_products_sku (sku),
  KEY idx_products_status (status),
  KEY idx_products_category (category)
)
```

```sql
CREATE TABLE price_list_items (
  id INT NOT NULL AUTO_INCREMENT,
  product_id INT NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  unit_price DECIMAL(12, 2) NOT NULL,
  is_default TINYINT(1) NOT NULL DEFAULT 0,
  effective_from DATE NULL,
  PRIMARY KEY (id),
  KEY idx_price_product (product_id)
)
```

```sql
CREATE VIEW active_skus AS
SELECT
  p.sku,
  p.name,
  p.category,
  p.status,
  p.cost,
  pli.currency,
  pli.unit_price,
  ROUND((pli.unit_price - p.cost) / pli.unit_price * 100, 1) AS margin_pct
FROM products p
LEFT JOIN price_list_items pli ON pli.product_id = p.id AND pli.is_default = 1
WHERE p.status = 'Active'
```

## Enthaltene Ansichten und Abfragen

Die Verfügbarkeit von Ergebnisdarstellungen hängt von den aktivierten Funktionen und Berechtigungen Ihrer Site ab.

- `active_skus` · SQL-Ansicht

Ergebnisdarstellung: Karten, Tabelle

- `price_by_category` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `sku_count_by_status` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Diagramm

- `active_sku_count` · Gespeicherte Abfrage

Ergebnisdarstellung: Kennzahlen, Inline-Wert

## SQL-Beispiele

Diese Abfragen stammen aus der öffentlichen Vorlage. Bei der Installation erhalten Objektnamen das gewählte Präfix. Parametrisierte Abfragen benötigen Parameterwerte in Simple DB.

### `price_by_category`

```sql
SELECT
  category,
  ROUND(AVG(unit_price), 2) AS avg_unit_price,
  ROUND(AVG(cost), 2) AS avg_cost
FROM active_skus
GROUP BY category
ORDER BY avg_unit_price DESC
```

### `sku_count_by_status`

```sql
SELECT
  status,
  COUNT(*) AS sku_count
FROM products
GROUP BY status
ORDER BY status
```

## Fiktive Beispieldaten

Die folgende INSERT-Anweisung stammt aus den Beispieldaten der Vorlage. Namen, Kontakte und Geschäftswerte sind fiktiv; Preise im Produktkatalog sind Beispieldatensätze und keine Simpleasyty-Preise.

**Fiktive Beispieldaten** 

```sql
INSERT INTO products (id, sku, name, category, status, description, cost) VALUES
  (1, 'PLT-100', 'Platform Starter', 'Subscription', 'Active', 'Entry plan for small teams', 8.00),
  (2, 'PLT-200', 'Platform Growth', 'Subscription', 'Active', 'Includes automation', 22.00),
  (3, 'PLT-ENT', 'Platform Enterprise', 'Subscription', 'Active', 'SSO, audit, and priority support', 90.00),
  (4, 'PLT-LEG', 'Legacy Desktop', 'Subscription', 'Retired', 'No longer sold', 7.00),
  (5, 'SVC-ONB', 'Onboarding package', 'Services', 'Active', 'Two-week guided setup', 1400.00),
  (6, 'SVC-TRN', 'Admin training', 'Services', 'Active', 'Half-day live workshop', 600.00),
  (7, 'SVC-MIG', 'Data migration', 'Services', 'Active', 'Import from spreadsheets and legacy tools', 2100.00),
  (8, 'ADD-SSO', 'SSO and SCIM', 'Add-on', 'Active', 'Identity provider integration', 3.00),
  (9, 'ADD-AUD', 'Audit log retention', 'Add-on', 'Active', 'Extended 24-month audit history', 4.00),
  (10, 'ADD-API', 'API burst pack', 'Add-on', 'Retired', 'Superseded by Platform Enterprise', 2.00),
  (11, 'HW-KEY', 'Security key', 'Hardware', 'Active', 'FIDO2 hardware token', 18.00),
  (12, 'HW-ROOM', 'Conference room kit', 'Hardware', 'Active', 'Camera, speakerphone, and mount', 310.00),
  (13, 'HW-BADGE', 'Badge reader', 'Hardware', 'Retired', 'End of life', 40.00)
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
