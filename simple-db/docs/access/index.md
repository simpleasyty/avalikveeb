---
url: https://simpleasyty.com/simple-db/docs/access/
language: en
---

ACCESS & SECURITY

# Access and sharing

Understand app access and object restrictions before sharing Simple DB data.

## Access to the app

Site administrators manage who can open and use the app through Administration. The app can allow anyone or members of selected groups. If you cannot enter the workspace, ask your site administrator to check this setting.

## Restrictions on each object

Tables, views and saved queries have their own access rules. Open the object's properties and go to Restrictions. Grant access to users, groups or everyone as appropriate.

Read permits viewing, Write includes reading and changing data, and Admin includes managing the object's restrictions. You need Admin on the object to change its restrictions.

## Share the data a query needs

Review access to both a saved query and the tables or views it reads. Sharing the query alone is not enough when its data sources remain inaccessible. Test the complete workflow with a member of the intended audience.

## If something is missing

Check that you opened the right product installation and project scope. Then ask the object administrator to review Restrictions. For an embed, also check access to its host page or issue and confirm the source still exists.

## Public results and source permissions

From Simple DB 5.0.0, an author can explicitly publish a read-only result on an anonymously readable Confluence page. Since 5.1.0, a signed-in visitor whose source read is denied can also see that authorized public result. The author’s app and source permissions are rechecked; the visitor does not receive permissions on the underlying objects or access to SQL Studio.

- [Publish a public result](https://simpleasyty.com/simple-db/docs/public-pages/)
