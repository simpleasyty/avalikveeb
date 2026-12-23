---
url: https://simpleasyty.com/guides/publish-sql-results-on-public-pages/
language: en
---

Simple DB

# Publish a read-only SQL result on a public Confluence page

A public dashboard is a deliberate publication of selected data. Start with a harmless sample result and confirm the complete selected row and column scope before using operational data. Hiding fields in a table, card or chart does not remove them from a public result.

Go further  25 min to try

## What you will build

A published, read-only sample result available on an anonymously readable page, with its source authorization and visitor behavior checked.

## Before you start

- Simple DB 5.0.0 or later for public reading; 5.1.0 or later for the corrected signed-in visitor behavior.

- Confluence site, space and page settings that allow anonymous reading, and a publishing author authorized to read the source.

## Worked example

A SELECT containing only intentionally public values

```sql
SELECT 'Operational update' AS title,
       11 AS approved_controls,
       12 AS required_controls;
```

1

## Decide what may become public

Review every selected column and returned row, including fields hidden by the view. Use explicit column selection and fixed parameters. The public workflow supports SELECT and up to 5,000 result rows; a narrow summary is easier to audit than an unrestricted operational dataset.

2

## Prepare the page's access

Confirm anonymous access at site, space and page level. Test the page itself while signed out before investigating the macro. Public macro settings do not make a private Confluence page readable or publish private source pages automatically.

3

## Save an authorized macro

Create a saved query using the sample, insert the Simple DB macro and choose the source and presentation. Enable Allow anonymous reading on public pages, save the macro and publish the page. A normal existing macro remains private unless this option is explicitly enabled.

4

## Test two visitor paths

Open the published page in a signed-out browser and then as a signed-in user without source Read access. On 5.1.0 or later, the latter can see the same separately authorized public result. A user with source Read access retains the normal source result and capabilities.

5

## Verify the publication boundary

Confirm that public readers receive the intended complete selection and a read-only presentation. The publishing author's app and source permissions remain part of authorization and are checked again. Public reading grants no permissions on the underlying database objects.

6

## Plan updates and withdrawal

Review changed SQL, parameter values and source authorization before saving a new public version. To withdraw public access, disable the macro's public-reading setting and publish, or remove anonymous page access as appropriate. Recheck the signed-out page instead of assuming a hidden widget revoked the data.

## Check your result

- The page and sample macro load while signed out.

- A signed-in visitor without source Read sees the authorized read-only result on 5.1.0+.

- Disabling public reading and publishing blocks public macro results; no hidden source column was treated as private.

## If something does not look right

### The page is readable but the macro is not

Check the published macro setting, fixed parameters and the publishing author's current app and source permissions.

### Signing in produces a source-permission error

Check the installed app version and update to 5.1.0 or later, then verify the public setting and anonymous page access again.

## Continue with the documentation

- [Public-reading requirements](https://simpleasyty.com/simple-db/docs/public-pages/)

- [Source access](https://simpleasyty.com/simple-db/docs/access-control/)

- [Macro configuration](https://simpleasyty.com/simple-db/docs/macros/)

- [App upgrade permissions](https://simpleasyty.com/simple-db/docs/install/)

## Questions about this workflow

**Does hiding a column keep it private in a public macro?** 

No. The complete selected result is public, including columns hidden by presentation. Remove private fields from the SQL selection itself.
