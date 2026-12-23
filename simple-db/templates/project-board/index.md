---
url: https://simpleasyty.com/simple-db/templates/project-board/
language: en
---

Simple DB

# Project & task board — Simple DB

Connect projects and tasks to inspect open work, workload and status summaries.

Name in the app: `Project & task board` · Template version: 2.3.0

## Who it is for

Delivery managers and project teams

## The business problem

Task lists become hard to compare when every project uses a different spreadsheet. Linking tasks to projects gives reporting a consistent model.

## What you can do

- Review open tasks with their project.

- Summarize work in progress by status.

- Use the supplied data as a starting point for your own delivery process.

## Included tables and data model

- `projects`

- `tasks`

These are logical relationships used by the template queries. Forge SQL does not enforce foreign keys.

- `tasks``projects`

**Table definitions** 

```sql
CREATE TABLE projects (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Active',
  owner_name VARCHAR(255) NULL,
  start_date DATE NULL,
  target_date DATE NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_projects_status (status)
)
```

```sql
CREATE TABLE tasks (
  id INT NOT NULL AUTO_INCREMENT,
  project_id INT NOT NULL,
  title VARCHAR(255) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'Todo',
  assignee_name VARCHAR(255) NULL,
  due_date DATE NULL,
  story_points INT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_tasks_project (project_id),
  KEY idx_tasks_status (status)
)
```

```sql
CREATE VIEW open_tasks AS
SELECT t.id, p.name AS project_name, t.title, t.status, t.assignee_name, t.due_date, t.story_points
FROM tasks t
JOIN projects p ON p.id = t.project_id
WHERE t.status <> 'Done'
```

## Included views and queries

Result presentation availability depends on the features enabled for your site and your permissions.

- `open_tasks` · SQL view

Result presentation: Cards

- `tasks_by_status` · Saved query

Result presentation: Metrics, Chart

- `tasks_by_project` · Saved query

Result presentation: Metrics, Chart

- `wip_metrics` · Saved query

Result presentation: Metrics

## SQL examples

These queries come from the public template. Installation applies the chosen prefix to object names. Parameterized queries need parameter values in Simple DB.

### `tasks_by_status`

```sql
SELECT status, COUNT(*) AS task_count
FROM tasks
GROUP BY status
ORDER BY FIELD(status, 'Todo', 'Doing', 'Blocked', 'Done')
```

### `tasks_by_project`

```sql
SELECT
  p.name AS project_name,
  COUNT(t.id) AS task_count,
  COALESCE(SUM(t.story_points), 0) AS story_points
FROM projects p
LEFT JOIN tasks t ON t.project_id = p.id
GROUP BY p.id, p.name
ORDER BY task_count DESC, p.name
```

## Fictional sample data

The following INSERT is from the template sample dataset. Names, contacts and commercial values are fictional; product-catalog prices are sample records, not Simpleasyty pricing.

**Fictional sample data** 

```sql
INSERT INTO projects (id, name, status, owner_name, start_date, target_date) VALUES
  (1, 'Website relaunch', 'Active', 'Elena Soto', '2026-09-01', '2026-11-30'),
  (2, 'Q4 billing upgrade', 'Active', 'Priya Shah', '2026-10-01', '2026-12-15'),
  (3, 'Office move', 'Done', 'Lily Chen', '2026-05-01', '2026-07-01'),
  (4, 'Mobile app v2', 'Active', 'Omar Hassan', '2026-08-15', '2027-01-31'),
  (5, 'Data platform migration', 'On hold', 'Noah Kim', '2026-07-01', '2026-12-31')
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
