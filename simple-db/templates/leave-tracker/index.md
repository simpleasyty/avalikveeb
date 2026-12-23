---
url: https://simpleasyty.com/simple-db/templates/leave-tracker/
language: en
---

Simple DB

# Leave & PTO tracker — Simple DB

Review leave balances, requests and pending approvals with reusable queries.

Name in the app: `Leave & PTO tracker` · Template version: 2.3.1

## Who it is for

People operations and team managers

## The business problem

Leave requests and balances are easier to inspect when they share an explicit employee and year relationship. This starter provides records and queries for a team-owned workflow.

## What you can do

- Review requests waiting for approval.

- Compare entitlement with recorded usage.

- Adapt the sample approval query to your process; no payroll synchronization is implied.

## Included tables and data model

- `leave_balances`

- `leave_requests`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `leave_requests``leave_balances`

**Table definitions** 

```sql
CREATE TABLE leave_balances (
  id INT NOT NULL AUTO_INCREMENT,
  employee_name VARCHAR(255) NOT NULL,
  employee_email VARCHAR(255) NOT NULL,
  year INT NOT NULL,
  entitlement_days DECIMAL(6, 1) NOT NULL,
  used_days DECIMAL(6, 1) NOT NULL DEFAULT 0,
  PRIMARY KEY (id),
  UNIQUE KEY uq_balance_email_year (employee_email, year),
  KEY idx_balance_name (employee_name)
)
```

```sql
CREATE TABLE leave_requests (
  id INT NOT NULL AUTO_INCREMENT,
  balance_id INT NOT NULL,
  leave_type VARCHAR(64) NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  days_requested DECIMAL(6, 1) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Pending',
  notes VARCHAR(512) NULL,
  requested_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  decided_at TIMESTAMP NULL,
  PRIMARY KEY (id),
  KEY idx_leave_balance (balance_id),
  KEY idx_leave_status (status)
)
```

```sql
CREATE VIEW pending_approvals AS
SELECT r.id, b.employee_name, r.leave_type, r.start_date, r.end_date, r.days_requested, r.requested_at
FROM leave_requests r
JOIN leave_balances b ON b.id = r.balance_id
WHERE r.status = 'Pending'
```

```sql
CREATE VIEW leave_balance_status AS
SELECT
  b.id,
  b.employee_name,
  b.year,
  b.entitlement_days AS goal,
  b.used_days AS actual,
  (b.entitlement_days - b.used_days) AS remaining
FROM leave_balances b
```

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `pending_approvals` · SQL view

Result presentation: Cards

- `leave_balance_status` · SQL view

Result presentation: Metrics

- `leave_by_type` · Saved query

Result presentation: Metrics, Chart

- `requests_by_status` · Saved query

Result presentation: Metrics, Chart

- `pending_days_total` · Saved query

Result presentation: Metrics, Inline value

- `approve_leave` · Saved query

Result presentation: Status

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

### `leave_by_type`

```sql
SELECT
  leave_type,
  SUM(days_requested) AS total_days,
  COUNT(*) AS request_count
FROM leave_requests
WHERE status <> 'Denied'
GROUP BY leave_type
ORDER BY total_days DESC
```

### `requests_by_status`

```sql
SELECT
  status,
  COUNT(*) AS request_count,
  SUM(days_requested) AS total_days
FROM leave_requests
GROUP BY status
ORDER BY FIELD(status, 'Pending', 'Approved', 'Denied')
```

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

```sql
INSERT INTO leave_balances (id, employee_name, employee_email, year, entitlement_days, used_days) VALUES
  (1, 'Priya Shah', 'priya@example.com', 2026, 25.0, 9.0),
  (2, 'Noah Kim', 'noah@example.com', 2026, 25.0, 14.0),
  (3, 'Elena Soto', 'elena@example.com', 2026, 22.0, 6.0),
  (4, 'Omar Hassan', 'omar@example.com', 2026, 25.0, 22.0),
  (5, 'Lily Chen', 'lily@example.com', 2026, 20.0, 3.0),
  (6, 'Marcus Reed', 'marcus@example.com', 2026, 25.0, 11.0),
  (7, 'Aiko Tanaka', 'aiko@example.com', 2026, 24.0, 20.0),
  (8, 'Sofia Duarte', 'sofia@example.com', 2026, 22.0, 15.0)
```

## Install this template

- Ask a Confluence Cloud administrator to install Simple DB from Marketplace.

- Open Apps → Simple DB → Templates, find the template by its original catalog name and inspect the included objects.

- Choose Install, review the project, object-name prefix and sample-data options, then confirm. Open the installed objects in Studio.

- Adapt the sample records and queries. Review the impact and preserve your data before updating or replacing installed objects.

## Storage and access

Relational data uses Atlassian Forge SQL; supporting configuration uses Forge KVS. Access depends on app, object and page permissions. Confluence and Jira installations have separate databases. Review the linked storage, retention and access documentation before adding operational data.

## Related documentation

- [Use templates](https://simpleasyty.com/simple-db/docs/templates/)

- [Use named SQL parameters](https://simpleasyty.com/simple-db/docs/sql-parameters/)

- [Access and sharing](https://simpleasyty.com/simple-db/docs/access/)

- [Data residency](https://simpleasyty.com/simple-db/docs/data-residency/)

- [Storage in Forge](https://simpleasyty.com/simple-db/docs/forge-storage/)

## Simple DB

[View on Atlassian Marketplace](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence)

[Read or write a Marketplace review](https://marketplace.atlassian.com/apps/2712410056/simple-db-for-confluence?hosting=cloud&tab=reviews)

Feedback is welcome from every user. Reviews are voluntary and are not tied to support or rewards.

[Contact support or share feedback](https://simpleasyty.com/support/)
