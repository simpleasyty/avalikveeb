---
url: https://simpleasyty.com/simple-db/docs/quick-start/
language: en
---

GETTING STARTED

# Quick start

Create a table, run a query and add its results to a Confluence page.

## Before you begin

Install the app and check that you can open its workspace and edit the Confluence page where you want to add a macro.

## Choose the macro for your starting point

### Simple DB macro

Use the Simple DB macro for a result set from a table, view or saved query. Choose the source, provide any required parameters, then configure a table, cards or metrics view and review the preview.

### Simple DB value macro

Use Simple DB value when a sentence needs one scalar result. Configure the source and value in the inline macro. Use the full Simple DB macro when readers need several rows or interactive result controls.

## The practical difference

The Simple DB macro shows a result set; Simple DB value shows one value within page text. Both refer to objects in the current Confluence installation.

## Try your first workflow

### 1. Open Studio

Ask your Atlassian administrator to install Simple DB for the product you use. Open Simple DB from Apps in Confluence or Jira, then go to Studio. Your account needs access to the app.

Choose New SQL editor, or use + in the tab bar. Run each statement below separately with Run. The example creates a new table named help_tasks; use another name throughout if that table already exists.

### 2. Create a table

Run this statement to create three columns. The id column is the primary key: each row must have a different ID.

```sql
CREATE TABLE help_tasks (
  id INT NOT NULL PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  status VARCHAR(20) NOT NULL
);
```

### 3. Add a row

Run this statement once to insert a sample task. Running it again with the same ID will fail because the primary key must be unique.

```sql
INSERT INTO help_tasks (id, title, status)
VALUES (1, 'Review onboarding', 'Open');
```

### 4. Read your data

Run this query. The results should contain one row: ID 1, title Review onboarding and status Open.

```sql
SELECT id, title, status
FROM help_tasks
WHERE status = 'Open'
ORDER BY id
LIMIT 20;
```

### 5. Keep the query

Save the SELECT as a named query using the editor's save action. It will appear under Queries in the browser, ready to reopen or use as an embed source.

Before sharing results, review access to the saved query and the data it reads. Read the Confluence macro guide to display supported results on a page.
