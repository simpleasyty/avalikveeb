---
url: https://simpleasyty.com/simple-db/templates/codegeist-2026-horizon/
language: en
---

Simple DB

# Codegeist 2026 — Project Horizon — Simple DB

Review launch readiness with connected controls, evidence and approvals.

Name in the app: `Codegeist 2026 — Project Horizon` · Template version: 1.0.0

## Who it is for

Launch leads, operations, security and compliance teams

## The business problem

A launch decision needs more than a status label. This fictional sample connects each required control with its owner, evidence and approval so the team can find the last blocker and review what changed.

## What you can do

- Start with 11 of 12 required controls ready and identify the remaining recovery-test approval.

- Record the approver and inspect the linked evidence before reviewing the updated readiness result.

- Reuse the saved queries and views on Confluence pages; readiness supports the decision and does not authorize a launch.

## Included tables and data model

- `launches`

- `areas`

- `controls`

- `evidence`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `areas``launches`

- `controls``launches`

- `controls``areas`

- `evidence``controls`

- `control_context``controls`

- `launch_assessment``control_context`

**Table definitions** 

```sql
CREATE TABLE launches (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(120) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  snapshot_date DATE NOT NULL,
  target_launch_date DATE NOT NULL,
  PRIMARY KEY (id)
)
```

```sql
CREATE TABLE areas (
  id INT NOT NULL AUTO_INCREMENT,
  launch_id INT NOT NULL,
  name VARCHAR(80) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_areas_launch (launch_id)
)
```

```sql
CREATE TABLE controls (
  id INT NOT NULL AUTO_INCREMENT,
  launch_id INT NOT NULL,
  area_id INT NOT NULL,
  code VARCHAR(32) NOT NULL,
  name VARCHAR(180) NOT NULL,
  owner_name VARCHAR(120) NOT NULL,
  approval_status VARCHAR(24) NOT NULL DEFAULT 'Pending',
  approved_by VARCHAR(120) NULL,
  approval_note VARCHAR(500) NULL,
  PRIMARY KEY (id),
  KEY idx_controls_launch (launch_id),
  KEY idx_controls_area (area_id)
)
```

```sql
CREATE TABLE evidence (
  id INT NOT NULL AUTO_INCREMENT,
  control_id INT NOT NULL,
  result VARCHAR(24) NOT NULL,
  summary VARCHAR(800) NOT NULL,
  reviewed_on DATE NOT NULL,
  document_url VARCHAR(1024) NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_evidence_control (control_id)
)
```

```sql
CREATE VIEW control_context AS
SELECT c.id AS control_id, c.launch_id, c.area_id,
  COALESCE(a.name, 'Unassigned') AS area,
  c.code AS control_code, c.name AS control_name, c.owner_name,
  c.approval_status, c.approved_by, c.approval_note,
  e.result AS evidence_result, e.summary AS evidence_summary,
  e.reviewed_on, e.document_url,
  IF(a.id IS NOT NULL AND e.result = 'Passed'
    AND c.approval_status = 'Approved'
    AND LENGTH(TRIM(COALESCE(c.approved_by, ''))) > 0, 1, 0) AS control_ready,
  IF(a.id IS NULL, 'Area assignment missing',
    IF(e.id IS NULL, 'Evidence missing',
      IF(e.result <> 'Passed', 'Evidence has not passed',
        IF(c.approval_status <> 'Approved', 'Approval pending',
          IF(LENGTH(TRIM(COALESCE(c.approved_by, ''))) = 0,
            'Approver missing', 'Ready'))))) AS blocking_reason
FROM controls c
LEFT JOIN areas a ON a.id = c.area_id AND a.launch_id = c.launch_id
LEFT JOIN evidence e ON e.control_id = c.id
```

```sql
CREATE VIEW launch_assessment AS
SELECT l.id AS launch_id, l.name AS launch_name, l.owner_name,
  l.snapshot_date, l.target_launch_date,
  COUNT(cc.control_id) AS total_controls,
  COALESCE(SUM(cc.control_ready), 0) AS approved_controls,
  COUNT(cc.control_id) - COALESCE(SUM(cc.control_ready), 0) AS pending_controls,
  IF(COUNT(cc.control_id) = 0, 'No controls configured',
    IF(COUNT(cc.control_id) = COALESCE(SUM(cc.control_ready), 0),
      'Ready for launch review', 'Approval pending')) AS readiness
FROM launches l
LEFT JOIN control_context cc ON cc.launch_id = l.id
GROUP BY l.id, l.name, l.owner_name, l.snapshot_date, l.target_launch_date
```

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `control_context` · SQL view

Result presentation: Table

- `launch_assessment` · SQL view

Result presentation: Table

- `readiness_summary` · Saved query

Result presentation: Table

- `approvals_by_area` · Saved query

Result presentation: Chart

- `launch_blockers` · Saved query

Result presentation: Table

- `evidence_overview` · Saved query

Result presentation: Table

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

### `readiness_summary`

```sql
SELECT launch_id, launch_name, readiness,
  approved_controls, pending_controls, total_controls, owner_name, snapshot_date
FROM launch_assessment
ORDER BY launch_id
```

### `approvals_by_area`

```sql
SELECT area,
  SUM(control_ready) AS approved_controls,
  COUNT(*) - SUM(control_ready) AS pending_controls
FROM control_context
WHERE launch_id = 1
GROUP BY area
ORDER BY area
```

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

```sql
INSERT INTO launches (id, name, owner_name, snapshot_date, target_launch_date) VALUES
  (1, 'Project Horizon', 'Alex Morgan', '2026-12-14', '2026-12-18')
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
