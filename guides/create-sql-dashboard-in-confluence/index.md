---
url: https://simpleasyty.com/guides/create-sql-dashboard-in-confluence/
language: en
---

Simple DB

# Build your first SQL dashboard in Confluence

Start with four practice tasks before connecting production data. This exercise creates a small table in your installation, then uses a checked SELECT to teach named parameters, saved views and page macros. Use a fresh practice-table name throughout if guide_tasks already exists.

Get started  25 min to try

## What you will build

A Confluence page showing a reusable task query. With status Open, Alpha and Gamma appear with 8 and 3 hours.

## Before you start

- Simple DB for Confluence installed and access to SQL Studio.

- Permission to create the practice table, save a query and edit a test page; later, Read access for your intended audience on source objects.

## Worked example

Run this SELECT with status set to Open

```sql
SELECT task, team, hours
FROM guide_tasks
WHERE status = :status
ORDER BY hours DESC;
```

1

## Create a small practice dataset

Open Apps → Simple DB and SQL Studio. Execute the CREATE and INSERT statements below separately, once each. They create guide_tasks and add four records in your installation. Use a different name consistently if that table already exists; repeating INSERT will conflict with the task primary keys.

```sql
CREATE TABLE guide_tasks (
  task VARCHAR(80) NOT NULL PRIMARY KEY,
  team VARCHAR(40) NOT NULL,
  status VARCHAR(20) NOT NULL,
  hours INT NOT NULL
);

INSERT INTO guide_tasks (task, team, status, hours)
VALUES ('Alpha', 'Platform', 'Open', 8),
       ('Beta', 'Platform', 'Done', 5),
       ('Gamma', 'Support', 'Open', 3),
       ('Delta', 'Support', 'Done', 0);
```

2

## Check the query's scope

Run the worked-example SELECT above and supply Open for :status. Expect Alpha and Gamma ordered by hours. Change the parameter to Done and rerun: Beta and Delta should appear. SQL parameters select database rows for that execution; a view's search and filter controls only narrow rows that were already loaded.

3

## Save the query and presentation

Save the SQL as a named query, keeping :status in the SQL text. Configure a Table result view, choose the columns and enable the reader controls you need. Apply its settings and save the view on the source when you want to reuse it from more than one macro.

4

## Embed the saved source

Edit a Confluence page, insert the Simple DB macro and select the saved query. Bind status to a fixed Open value for this first dashboard, then select the saved Table view. Check the macro preview, save the macro and publish the page.

5

## Decide what readers can change

A block macro can expose supported parameters when readers should rerun the source with another value. Keep them fixed when the page communicates a defined report. Inline value macros do not expose reader parameters. Try view filters separately so their local behavior is clear.

6

## Replace the sample with real data carefully

Once the workflow is familiar, reference your actual tables and use explicit selected columns. Check source and app access with the intended reader account. Confluence and Jira installations have separate databases; a query saved in one installation does not make its records available in the other.

## Check your result

- Open returns Alpha (8) and Gamma (3); Done returns Beta (5) and Delta (0).

- The published fixed-Open macro matches the Studio result.

- A local view filter does not update the SQL or silently become another reader's saved starting view.

## If something does not look right

### Studio asks for a missing parameter

Keep the :status placeholder in SQL and provide a value through the parameter panel or macro binding. Do not remove quotes from ordinary SQL string literals.

### The author sees data but a reader cannot

Check app and source Read access for that reader. Publishing a normal macro does not grant database permissions.

## Continue with the documentation

- [SQL editor](https://simpleasyty.com/simple-db/docs/sql-editor/)

- [Named parameters](https://simpleasyty.com/simple-db/docs/sql-parameters/)

- [Saved views](https://simpleasyty.com/simple-db/docs/result-views/)

- [Page macros](https://simpleasyty.com/simple-db/docs/macros/)

## Questions about this workflow

**Does this exercise create sample database data?** 

Yes. The first step creates guide_tasks and inserts four records. Use a separate practice name if that table exists, and execute each setup statement only once.
