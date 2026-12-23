---
url: https://simpleasyty.com/simple-db/docs/public-pages/
language: en
---

ACCESS & SECURITY

# Publish read-only results on public pages

Explicitly allow anonymous macro reading and choose exactly which SQL data may be public.

## Before you publish

Anonymous reading is available from Simple DB 5.0.0. Update the Confluence app and ask your administrator to review any new permissions requested by Atlassian. Version 5.0.0 adds a permission to check Confluence content permissions; it does not automatically make existing macros public.

Your Confluence site, space and published page must already allow anonymous access. Ask your Confluence administrator to configure that access first. Simple DB does not enable public access for the site or space.

## Enable and publish a public result

Edit the Confluence page and open the Simple DB or Simple DB value macro editor. Select the source, review the result and enable Allow anonymous reading on public pages. Save the macro, then publish the page. A current Live Doc does not need a separate publication step.

This supports tables, charts, cards and Metrics/KPI results in the Simple DB macro, and single inline values in Simple DB value. Public readers receive a read-only result; SQL Studio and the source tables are not opened to them.

- [Configure a page macro](https://simpleasyty.com/simple-db/docs/macros/)

## Use SELECT and fixed parameters

Public reading uses the SELECT and presentation authorized when the macro was saved, with a maximum of 5,000 result rows. Set every named parameter to Fixed. Context and Expose bindings and SQL writes are not supported in the public view.

Rows are queried at read time rather than frozen as an exported copy. To publish changes to the saved query or presentation, save the macro again and publish the page. Saving a reusable source view alone does not update the authorized public presentation.

## Select only public columns

The complete selected result is publicly readable, including columns hidden by the presentation. Restrict columns and rows in the SQL SELECT and WHERE clauses. Hiding a column or applying a display filter does not restrict access to the loaded result. Never publish a source that selects confidential fields.

## What readers see when signed in

Since Simple DB 5.1.0, signing in does not prevent a visitor without source Read access from seeing an otherwise authorized public result. The public page and macro must still meet all public-reading requirements.

- The public view does not grant Read, Write or Admin on the underlying database objects.

- Private or restricted pages and macros without public reading enabled do not gain access through this path.

- The page editor keeps the normal draft behavior. A write failure does not switch to a public query.

| Reader | Result |
| --- | --- |
| Signed out | The authorized public result, in read-only mode. |
| Signed in with source Read access | The normal source result, with the account’s existing capabilities. |
| Signed in without source Read access | If the source read is denied, the same authorized public result in read-only mode. |

## Withdraw access and publish changes

Each public read checks that the published page is anonymously readable and that the publishing author still has the required app and source permissions. Restricting page access or revoking the author’s permissions stops subsequent public reads. Refresh rechecks access and removes the displayed public result if it is no longer authorized.

To withdraw a public result, turn off Allow anonymous reading on public pages and save the macro. This stops public reading immediately, even before publishing the page. Copied macro occurrences must be saved again with public reading enabled. When taking over another author’s public macro, confirm republishing as yourself before saving. Data already downloaded by a reader cannot be recalled.

## Check the published page

Test the published page while signed out, then with a signed-in account that has no source Read access. Both should see the authorized public result in read-only mode. Also test an account with Read to confirm its normal source view. If the behavior differs, check the installed version, public-page access and the macro’s saved public-reading setting.

- [Troubleshoot public-page results](https://simpleasyty.com/simple-db/docs/troubleshooting/)

- [Simple DB 5.0.0 release notes](https://simpleasyty.com/changelog/whats-new/#db-v5-0-0)

- [Simple DB 5.1.0 release notes](https://simpleasyty.com/changelog/whats-new/#db-v5-1-0)
