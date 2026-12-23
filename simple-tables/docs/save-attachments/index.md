---
url: https://simpleasyty.com/simple-tables/docs/save-attachments/
language: en
---

STORAGE & PRIVACY

# Save table data as an attachment

At the bottom of table setup, choose Store as → Attachment and save the macro. Simple Tables keeps the static table data in a JSON attachment on the current Confluence page.

See it in action

Public demo in English · No sign-in required

[Try the live example](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/134414337)[All demos](https://simpleasyty-demo.atlassian.net/wiki/spaces/TABLEDEMO/pages/133464097)

## What is saved?

The storage choice determines where Simple Tables keeps the data it uses to display the table.

### Newly saved table

Simple Tables creates a JSON attachment with the prepared table rows. It does not preserve an uploaded CSV or Excel file as the original source file.

### Existing attachment as a source

If the table already reads a Confluence attachment, changing only column settings keeps that attachment. It does not create another file.

### Other storage choices

Page Content and Atlassian Store are separate choices. Your administrator controls which ones are available.

## When is it available?

Store as → Attachment appears for tables whose data is saved with the macro. Tables that read a live source or use a native Confluence table follow a different data flow.

### Static data

Store as is available for pasted or uploaded data.

### Live sources and native tables

This storage choice is not shown for live sources, joined tables or native Confluence tables.

DATA STORAGE

## Related guides

Compare storage choices or learn how to use an existing page attachment as a data source.

[**Compare storage choices**](https://simpleasyty.com/simple-tables/docs/forge-storage/)[**Use data from attachments**](https://simpleasyty.com/simple-tables/docs/attachments/)
