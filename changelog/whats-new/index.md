---
url: https://simpleasyty.com/changelog/whats-new/
language: en
---

CHANGELOG

# What’s new

Product updates, improvements and fixes for Simple Tables, Simple Metadata and Simple DB.

## 2026

82 of 82 updates

### Version 5.1.0

Simple DBLatest

Released on December 23, 2026

Simple DB 5.1.0 fixes public macros that worked while signed out but showed a source-permission error after signing in.

#### Keep public results readable

- When a signed-in visitor lacks source Read access, a public-enabled macro can show the same authorized public result in read-only mode.

- Visitors with Read keep their normal source results and existing capabilities. Private pages, disabled public reading and withdrawn author permissions continue to block public results.

- The correction covers block macros and inline values. It grants no permissions on the underlying tables and does not change editor drafts or turn failed writes into public queries.

### Version 5.0.0

Simple DB

Released on December 22, 2026

Simple DB 5.0.0 adds anonymous reading for results on public Confluence pages.

#### Publish a read-only result

- Enable Allow anonymous reading on public pages in a Simple DB or Simple DB value macro, save it and publish the page. Confluence site, space and page access must already permit anonymous reading.

- Share tables, charts, cards, Metrics/KPI boards or inline values using an explicitly authorized SELECT and fixed parameters, with up to 5,000 result rows.

- The complete selected result is public, including columns hidden by its presentation. Choose only data intended for publication.

#### Review the app update

- This major version adds read:content.permission:confluence to check page permissions. Ask your administrator to review any permissions requested during the update. Existing macros remain private until explicitly enabled.

### Version 4.6.0

Simple DB

Released on December 16, 2026

Simple DB 4.6.0 gives table and card views the same configurable search and filter bar.

#### Choose reader controls

- In Display, choose Search & filter, Search only, Filter only or Hidden instead of a single on/off switch.

- When both modes are available, choose the default mode and set its search or filter conditions in the preview. Saved filters can stay applied while the bar is hidden from readers.

#### Structured filters for cards

- Filter cards with typed conditions, AND/OR groups and relative dates, using the same controls as tables.

- Search and filter loaded result rows across pages. Reader changes in a published macro remain local; use SQL or parameters to fetch other database rows.

### Version 4.5.0

Simple DB

Released on December 15, 2026

Simple DB 4.5.0 releases Metrics/KPI views for SQL read results in Studio and the Simple DB macro.

#### Build KPI boards

- Use selected numeric columns from the first row or create one tile per result row with label, value and optional goal columns.

- Configure metric titles, descriptions, goals, comparisons and number formats. Display targets as numbers, progress bars or gauges, with Higher is better or Lower is better comparisons.

- Format large values with Humanized notation and arrange one to five tiles per row in Comfortable or Compact density.

#### Save and share

- Create a Metrics result view without a separate feature switch, save it on its source and reuse it on a Confluence page.

- Metrics is read-only and shows up to 48 tiles. Aggregate data in SQL before displaying a summary.

### Version 4.4.0

Simple DB

Released on December 15, 2026

Simple DB 4.4.0 is a minor version update.

### Version 4.3.0

Simple DB

Released on December 14, 2026

Simple DB 4.3.0 adds the Codegeist 2026 — Project Horizon template and improves template installation and SQL Studio.

#### Templates and Studio

- Try the new Project Horizon sample for a launch review with connected data, evidence and approvals.

- Preserve recommended views when installing template tables and SQL views. Studio applies an available non-table recommendation when opening an object, and newly opened saved queries run automatically.

#### SQL fixes

- Applying a template name prefix preserves SQL string literals, comments and named parameters.

### Version 4.2.0

Simple DB

Released on December 14, 2026

Simple DB 4.2.0 introduces Suggested Charts and a new chart editor for exploring SQL results and sharing reusable views.

#### Suggested Charts

- Discover ideas from your columns with live thumbnails and an explanation: trends, category breakdowns, rankings, record counts and numeric relationships.

- Use a complete suggestion for data preparation and presentation or compare presentations of an existing summary. Try alternatives to a customized chart before choosing Use this, with filters and compatible styling retained.

#### One chart workspace

- Refine groups, date periods, numeric ranges, calculations, filters, sorting and top N in Data. Inspect the summary and contributing rows in the preview table.

- Choose among ten presentations, including grouped, stacked and 100% stacked bars, lines, areas, scatter, pie and donut. Configure axes, series, rings, labels, colors and number formats, with Undo and explicit repair of missing columns.

- Create Chart views for read results without a separate Charts feature switch, save them on source objects and reuse them through the Simple DB macro. Template chart presets use the new chart configuration.

#### Studio improvements

- Keep result-view tab order stable when saving or removing saved versions, distinguish drafts and unsaved changes, and reopen settings by double-clicking a view tab.

- Prevent repeated automatic query runs while an execution is already active.

### Version 4.1.0

Simple DB

Released on December 12, 2026

Simple DB adds public Confluence results, background SQL imports and clearer feedback when working with data.

#### Public Confluence macros

- Explicitly enable anonymous reading for the Simple DB and Simple DB value macros on public Confluence pages. Public results support SELECT queries with fixed parameters and recheck page access and the publishing author's app and source permissions.

- Choose public rows and columns in SQL. Columns hidden by the presentation remain part of the public result.

#### SQL execution and imports

- SQL writes show a success confirmation, affected-row count and execution time. Open the table's Data tab or run SELECT to inspect its rows.

- Prepare and upload large SQL files with progress feedback, then track background execution and failure details in Processes. Preparation and upload can be cancelled before the import is queued.

- Imports stop at the first SQL error. Earlier statements remain committed.

#### Filters and presentation

- Edit existing filter conditions, identify filtered columns in table headers and use selectors without clipped menus. Filtering loaded macro results no longer reloads the full macro.

- Use more compact row forms, consistent enum colors with options from loaded values, clearer hidden-column labels and truncated previews, and simpler missing-source notices.

### Version 3.4.0

Simple DB

Released on November 23, 2026

Simple DB 3.4.0 makes Studio and page macros easier to configure and use.

#### Search and filters

- Filter loaded table results with typed conditions, AND/OR groups and relative dates. Save default filters and optionally hide the filter bar for readers.

- Search across loaded card results while keeping pagination and editing tied to the correct records.

#### Views and macro configuration

- Create, update and delete custom source views from the macro editor, with write permission checks and confirmation before deletion.

- Choose a source, then configure its view in a clearer two-step workspace. Identify the current source and review actionable errors in one place.

#### Studio and templates

- Refined loading, unavailable-object and permission states, navigation, field labels and tooltips.

- Clearer template previews and included views, plus consistent saved-view controls.

### Version 3.3.0

Simple DB

Released on November 23, 2026

Required permissions changed. Added: read:page:confluence, write:page:confluence, read:space:confluence, read:chat:rovo.

### Version 9.12.0

Simple TablesLatest

Released on November 18, 2026

#### Meet Tour & Skills

Find features with short guides inside the editor and keep your personal discoveries across tables.

#### Try it with sample data

New users can explore a ready-made table before connecting their own data. Resume an unfinished tour or replay it from Skills.

### Version 3.9.0

Simple MetadataLatest

Released on November 6, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 9.11.0

Simple Tables

Released on November 3, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 3.8.0

Simple Metadata

Released on November 3, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 2.1.0

Simple DB

Released on November 2, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 9.10.0

Simple Tables

Released on October 30, 2026

#### More reliable conversion checks

Fixes false unpublished-change warnings when Confluence only adds default formatting information. Actual page or draft changes still require a fresh review. If a check cannot be completed, the workspace explains the checking problem instead of claiming that edits are pending.

#### Recover when Confluence is slow

Conversion handles temporary read failures and missing save responses more reliably. It checks the published result without automatically repeating publication. If the result remains unconfirmed, follow the verification and page-reload guidance. Native tables are available for review while eligible Page Properties Reports are still being checked.

#### Keep native headings and original values

Headings such as =1+1 or A[0] remain text, and repeated headings keep independent column values through previews, calculations, joins and exports. Mixed values, leading-zero codes, long identifiers and numbers that would lose precision retain their original text. Incompatible currencies or percentage formats are not forced into one number format. Mixed text formatting and paragraph/list boundaries are better preserved.

### Version 3.7.0

Simple Metadata

Released on October 30, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 3.6.0

Simple Metadata

Released on October 27, 2026

#### Recover from temporary Confluence failures

Simple Metadata retries temporary Confluence failures while loading pages and checking access. If Confluence remains unavailable, administration and macros show a clear message with a way to retry the read. Loaded reports can recover through Refresh report. Access is checked again before protected metadata is displayed, and saves are not retried automatically.

#### Clearer guidance for Confluence guests

Guests on private pages now see an explanation that Simple Metadata currently supports guest macro viewing only on publicly accessible pages. A guest invitation alone does not enable metadata access on a private page; existing page and schema restrictions still apply.

#### Reliable product analytics

Fixes product usage analytics that could be disabled in some release builds. Guests and anonymous readers remain excluded from analytics. Browser privacy controls can still prevent analytics delivery.

### Version 9.9.0

Simple Tables

Released on October 24, 2026

#### More colors, arranged like Atlassian

Choose from 36 background colors in four rows of nine, with Default below the grid. Table, column and Enum backgrounds share the same palette. Text colors have their own two-row palette and a White option. Previously saved colors are preserved.

#### Clearer headers on dark backgrounds

Automatic table text and header icons adjust to the background for better contrast. Sorting and grouping controls remain readable while you hover or use them. Active filters appear in the upper-right corner of each heading, filled with their rule color. A contrasting edge keeps the marker visible on similar backgrounds. Active sorting uses a subtle tonal fill with its priority number integrated. Explicit text choices and preserved Confluence text formatting keep their colors.

#### A quieter Incognito marker

A small corner ribbon replaces the boxed Incognito icon in the column heading. Hover over it or focus it with the keyboard to read the editor-only explanation.

### Version 3.5.0

Simple Metadata

Released on October 24, 2026

#### Ten more Confluence fields in Metadata Reports

Add Page status, Page owner, Date created, Contributors and Labels to your reports, plus Page creator, Last editor, Last page modified, Lifecycle and Version. Together with Page title, Space, Last modified, Page ID and Space ID, fifteen system fields are available.

#### Clearer context for page governance

See the editorial page status with its Confluence color, distinguish it from the current or archived lifecycle, and identify the owner, creator and latest editor separately. Contributors lists distinct authors from retrieved page versions; older authors may be omitted on pages with long histories. Last page modified shows the Confluence page-version timestamp; the existing Last modified column continues to show when metadata was saved.

#### Choose the columns you need

Edit Metadata Report and open Add columns → System fields. Existing saved layouts keep their columns, order and formatting until you change them. Current Confluence context is retrieved for enabled columns in signed-in views under the viewer’s access. Anonymous and guest reports keep their existing public-only data-column behavior.

### Version 9.8.0

Simple Tables

Released on October 21, 2026

#### Recognize column types at a glance

Small header icons identify Text, Number, Date, Boolean and Enum columns. They are enabled by default for new tables and can be switched on or off in Display → Show column type icons. Existing tables keep their saved setting.

#### Follow grouping levels more easily

Grouping has its own header control beside sorting. Active groups show their order, while matching blue, purple, teal and amber accents connect the header controls with softly tinted group rows. Colors adapt to light and dark mode and respect custom table colors.

#### A fresh look for conversion suggestions

The familiar conversion banner has a softer purple, pink and yellow gradient. Its layout, conversion preview and suggestion preferences stay familiar.

### Version 9.7.0

Simple Tables

Released on October 20, 2026

#### Preview before you convert

Open a spacious migration workspace from the page banner. Compare Current data with the interactive Simple Tables Preview, inspect each table or report, and convert one item or all eligible items together. The conversion button names what will be published.

#### See more in your columns

Both native tables and Page Properties Reports can show repeated text as colored categories, explicit percentages as progress bars, formatted numbers and currencies, calendar dates and boolean indicators when their values support it. The detected settings carry through to the converted table; original content, native formatting and report title links are preserved.

#### Clearer loading and publication guidance

Reports load on request with an animated loading state and scan progress. Pending page edits pause previews and conversion for every item, even if only one changed. Publish in the Confluence editor, then review and select the updated content again. Checks are more reliable when another table on the page has already been converted. If the saved result cannot be verified, a dedicated screen guides you to reload and check the page and editor.

#### Explore the result

After conversion, see the converted tables, switch between tabs when several items were converted, and discover search, filters, grouping and calculations through contextual guides and a live Confluence demo. Discovery links open in a new tab. Preview searches, sorting and filters stay local.

#### Dismiss suggestions clearly

The banner action is now Dismiss. Choose whether to hide suggestions on this page or turn off the shown suggestion types for yourself across the site. Your existing preferences are kept.

### Version 3.4.0

Simple Metadata

Released on October 19, 2026

#### Metadata on public Confluence pages

Visitors can read the Simple Metadata macro and Metadata Reports without signing in when Confluence already allows anonymous access to the pages. Capture macros show current metadata without editing, repair or history actions.

#### Reports respect page access

Public reports include only publicly readable source pages and enabled data columns, while keeping saved page and fixed filters. Search, sorting, grouping, exposed filters, fullscreen and CSV remain available when configured. Editors only and Hide macro still hide capture macros, group-restricted schemas remain unavailable, and public viewers cannot access administration or Ask Rovo.

#### Native status colors in reports

Statuses imported from Confluence Page Properties use the Confluence palette, including green, yellow, blue and red. This also applies to existing schemas that saved native color names; explicitly configured hex colors stay unchanged. Labels remain legible on light and yellow backgrounds.

#### Clearer Page Properties discovery

Empty report searches show a clearer illustrated state, with guidance to check the selected space and shared label. Recently created reports may still be indexing in Confluence; wait a few minutes and try Find content again.

### Version 9.6.0

Simple Tables

Released on October 16, 2026

#### Publish pending edits, then convert

If a page has unpublished changes, review the latest saved draft and open the Confluence editor in the same tab. Publish the pending content and title changes there, including collaborators’ saved edits, then review again before converting your tables or Page Properties Reports.

#### Review the latest content

Changes made after review refresh the preview and selection before another confirmation. Convert one item or all eligible items together while keeping their positions and the rest of the page content. This conversion workflow applies to published pages; Live Docs are excluded.

#### A clearer next step when the result is uncertain

If publication cannot be confirmed, Reload page replaces the conversion action. Check the page and then its editor before trying again. Simple Tables does not automatically publish the conversion a second time.

#### Explore the live demo

Open the Confluence demo directly from Explore your table on Get started to try existing examples.

#### Suggestions with a clearer scope

Native table suggestions now start at 21 total rows, including the header; smaller tables stay out of banner review and bulk conversion. Page Properties Report suggestions start at 10 total rows, including the header (nine source pages); smaller reports also stay out of banner review and bulk conversion. Clearer messages adapt to tables, reports or both. Not here lets you hide suggestions for yourself on this page or turn off the shown suggestion types across the site. Restore hidden pages in Preferences without resetting the normal schedule.

### Version 9.5.0

Simple Tables

Released on October 15, 2026

#### A smoother Confluence workflow

Turn existing tables and Page Properties Reports into interactive views while keeping your team's content and familiar editing experience. Review the changes before publishing and get clearer confirmation afterwards.

#### Review reports at a glance

See how many pages and columns are included, with counts updating as your report loads.

#### Keep your content clear

Preserve bold, italic and links on their original text within each cell, so important details stay easy to recognize and read.

#### Suggestions on your terms

Conversion suggestions become less frequent when you do not open a preview: up to five appearances on the first active day, two on the next, then one. Two weekly reminders follow, then one every 30 days. Time away does not skip stages. Not today hides suggestions completely for at least 24 hours, leaving no tab and respecting longer scheduled waits. You can turn suggestions off in your preferences.

### Version 9.4.0

Simple Tables

Released on October 15, 2026

Rebuild of the conversion-preview update: clearer confirmations, live page and column counts, preserved inline formatting, and an account-wide 24-hour pause for conversion suggestions.

### Version 9.3.0

Simple Tables

Released on October 15, 2026

Clearer conversion previews and confirmations, live page and column counts, preserved inline formatting, and an account-wide 24-hour pause for conversion suggestions.

### Version 9.2.0

Simple Tables

Released on October 15, 2026

#### Convert Page Properties Reports on the page

Review and convert eligible native Page Properties Reports to live Simple Table macros. Each report keeps its source space, labels and supported property columns. Reports with settings that cannot be preserved stay native.

#### Use several labels in one live report

Select one or more Page Properties labels in a space. Pages matching any selected label appear once, even when they carry several matching labels. Existing single-label tables keep working, and horizontal property tables with a header row and one values row are read correctly.

#### One banner for all pending conversions

Native tables and Page Properties Reports share one banner, including pages with several reports. Review and convert each item separately, or publish all selected replacements in one new page version. Converted macros do not trigger suggestions; table and report suggestions have independent site and personal controls.

#### More dependable conversion checks

Conversion checks page versions, unpublished edits and source data before publishing, then verifies the published page and editor draft. Unreadable or incomplete reports are not converted, and native-table suggestions exclude merged cells, images and unsupported nested content.

#### Clearer product analytics privacy information

Our Privacy Policy describes pseudonymous analytics identifiers, site and installation context, administrator controls, and the 36-month event-retention setting. Table values and metadata entry values are not included in product event properties.

### Version 9.1.0

Simple Tables

Released on October 12, 2026

#### Convert native Confluence tables on the page

Editors with permission to change a page can now review a conversion suggestion above a published page with native tables. Preview the rows and columns, convert one table or all native tables on the page, and keep editing the content in the Simple Table with Body macro. Rows, cell content and native formatting stay in the macro. Conversion replaces each selected table in place and publishes one new page version.

#### Choose when to see suggestions

Not now collapses the banner on that page; Show migration brings it back. Never suggest again hides suggestions for your account, and you can restore them in Simple Tables → Preferences. Confluence administrators can turn suggestions off for the whole site in Simple Tables → Settings.

#### Protect unpublished page changes

If a draft contains unpublished changes or the table changes before conversion, Simple Tables stops and leaves the original table in place. An old draft identical to the published page does not block conversion.

### Version 9.0.0

Simple Tables

Released on October 12, 2026

Required permissions changed. Added: write:page:confluence.

### Version 8.7.0

Simple Tables

Released on October 12, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 8.6.0

Simple Tables

Released on October 9, 2026

#### Analyze with more flexible pivot tables

Add several Rows, Columns, and Values fields. Field order sets the row and column hierarchy, Columns can be left empty, and each value has its own Count, Sum, Average, Max, or Min calculation.

#### Control totals and empty columns

Switch row totals and column totals on independently. Hide empty columns removes pivot value columns only when every result is empty. Null or missing numeric values leave empty cells; zeros remain visible and take part in calculations.

#### Compare the pivot with its source

In Settings, switch between Pivot table and Original table in the Preview footer without changing the saved pivot. The Pivot controls are more compact, and the Preview area scrolls independently. Pivot results now remain consistent between page editing and page viewing.

#### Confirm Page Properties scope

The Settings preview footer now shows the saved space and label for a Page Properties table, making its source scope easier to verify.

### Version 8.5.0

Simple Tables

Released on October 5, 2026

#### Joined tables load with clearer progress

Large joins now appear in batches of 500 rows. Page view and Settings show loading progress, while the filter bar shows a provisional row count until the result is complete. The 10,000-row result limit still applies.

#### More reliable published joins

Existing joins with older column references now keep their source bindings. This also improves joins across imported and Confluence tables and chains of joined tables.

#### Clearer table and macro controls

Header, Data field and Visibility settings are aligned in the column editor. Header capitalization is enabled by default, editor-only visibility sits beside Visible, and Store as explains Atlassian Store in place. The two Simple Table macros have distinct icons in the Confluence macro picker.

### Version 3.3.0

Simple Metadata

Released on October 5, 2026

#### Clearer, more accurate Page Properties imports

Import progress counts each page once, including when Simple Metadata macros are added. Processes shows live page counts, macro-placement progress and a clearer process detail, while staying steady as work continues. A more useful message explains when Confluence has not indexed a Page Properties report yet.

#### Readable report statuses

Status colors in Metadata Reports now keep their text legible, including light and yellow backgrounds.

#### More ways to work with metadata

Page Properties import preserves the original macros. Ask Rovo can analyze a report when Rovo is enabled on your site and in report settings. Guided schema export and improved loading of larger reports support everyday administration.

### Version 3.2.0

Simple Metadata

Released on October 5, 2026

#### More dependable Page Properties migrations

Imports now checkpoint each page and recover more safely after interruptions. Adding Simple Metadata macros runs as a separate stage, with page-level results and retries for failed placements in Processes.

#### Find the right report

Discovery narrows reports to the chosen space and report label. Label suggestions come from that space, so unrelated reports no longer need to be scanned.

#### Review schema access before import

Choose space, page-label and contributor-group permissions for the new schema explicitly. Source filters no longer become access restrictions automatically. The final review shows selected restrictions and lets you choose the capture macro position, with top of page selected by default.

### Version 3.1.0

Simple Metadata

Released on October 5, 2026

#### Clearer imports and easier administration

Discover Page Properties reports or select a space and label, review the proposed fields and schema, then follow the background import through live progress and a page-by-page outcome report.

#### Import schema packages with guidance

Use the guided JSON or YAML package import and its validated example. Package import creates schemas only; use Page Properties import to bring in page data.

#### Work with metadata more easily

Metadata, Schemas and Processes tables now have more consistent search, filters, sorting, status labels, actions and pagination. Scoped export controls make it clearer what a metadata package includes. Background Confluence reads use the initiating user’s permissions, and larger entry lists load more efficiently.

### Version 3.0.0

Simple Metadata

Released on October 3, 2026

Required permissions changed. Added: read:chat:rovo, read:confluence-content.all, read:attachment:confluence, read:template:confluence, write:template:confluence.

### Version 8.4.0

Simple Tables

Released on September 29, 2026

#### Set up live Confluence tables in one view

Search, Columns and Preview stay visible together for Page Properties and Confluence Content. Use Basic or CQL search, choose fields and types, drag selected fields into order, and inspect the first ten rows. Page Properties scans show progress and can be stopped. Confluence status colors remain readable in the preview.

#### Refresh current data when you need it

Recent Confluence results are reused in the same browser for up to five minutes, scoped to site, account, page and source. The published table and Settings preview share fresh results. Use the refresh icon beside Search and Filter to request current data; hover to see the last successful update. The icon shows progress during a request, and the published table keeps its previous rows if a refresh fails.

#### Build calculated columns with help

The guided builder combines columns, numbers and text with operations, functions and conditions. Advanced mode supports direct formula entry. Valid calculations appear as a Draft in the table preview before you add them. Select columns by their displayed titles; references survive heading changes, and missing or circular references show clear errors. Calculations work with aggregates, joins and pivots while respecting Incognito protection.

#### Explore large tables more easily

Grouped pagination counts top-level groups and keeps expanded descendants together. Large groups reveal children in batches of 50; calculations and exports still use every row. Ungrouped tables offer up to 500 rows per page. Settings saves the default page size with the macro, while each viewer can keep a local choice for that macro.

#### Clearer settings and filters

New tables open in Filter mode by default; explicitly saved Search mode remains unchanged. The active mode is easier to distinguish. Closing changed settings asks whether to keep editing or discard changes, and saved-filter controls are easier to find.

#### Choose a source and preview files faster

One click opens Paste, Page Properties, Confluence Content or an available Join setup. Choosing a local file or page attachment opens a dedicated table preview as soon as it is read, before table configuration. Live integrations no longer show Incognito or Confidential controls, which apply only to eligible static data.

#### More categories detected as enums

Columns with up to 25 distinct values can now be detected automatically as enums when their values repeat often enough. Colors repeat when the palette is exhausted; the number of colors does not limit enum values.

### Version 8.3.0

Simple Tables

Released on September 21, 2026

#### Clearer source setup and live previews

Simple Tables 8.3.0 makes it easier to inspect source data and configure joins before publishing.

#### A clearer join wizard

Consistent headers and readable text guide you through source selection and column matching. After you choose both columns, one combined preview shows up to five result rows and updates for INNER or LEFT joins. Green indicators identify the same column name and type; they do not guarantee matching values. Drag the source cards, or reorder them with the keyboard, without losing your selected columns. Use Edit data to reopen a saved join.

#### Preview CSV and JSON as you edit

The table preview updates beside the editor after a short pause. It shows up to five rows while the counter reports all detected rows and columns; configuration retains the full dataset. Empty input has a neutral state, and unreadable data has clear guidance. The CSV/JSON file-content preview uses the same layout.

#### Consistent controls and illustrations

Shared artwork brings source selection and preview states together. The final settings screen uses Edit data instead of a redundant Back action. Long CSV lines scroll inside the editor without overlapping the preview or hiding the counter.

### Version 8.2.0

Simple Tables

Released on September 14, 2026

#### Atlassian Store: storage governance for enterprise teams

Simple Tables adds  **Atlassian Store** , a Forge storage option for static table rows. Teams choose where their data is saved, while Confluence administrators define which storage strategies editors can use.

#### Keep source rows with Atlassian

- Save rows in Atlassian-hosted Forge storage, separate from page content and page attachments.

- Use the encryption and data residency capabilities of the Atlassian platform without a Simpleasyty-hosted database for table storage.

- Keep the Forge source payload out of page content and attachment exports. Rendered data remains visible to authorized viewers, and enabled table downloads remain available.

#### One site policy, a choice for each table

- Manage storage in  **Apps → Simple Tables → Settings** , visible only to Confluence administrators.

- Enable Page Content, Attachment and Atlassian Store, and reorder enabled strategies to set the default.

- Editors select an allowed strategy in  **Store as** . Existing tables keep loading from their current storage; the policy applies when they are saved again.

#### Confidential uses Atlassian Store

- Enabling  **Confidential**  automatically selects Atlassian Store and locks the storage choice while the label is active.

- If the administrator has not enabled Atlassian Store, the toggle is disabled and explains that the editor must contact an administrator.

- The label remains a handling signal. Confluence permissions control access; changing storage does not erase previous attachments, page history or exported copies.

#### Incognito protects column values in Atlassian Store

- Enabling  **Incognito**  automatically selects and locks Atlassian Store, just like Confidential. It requires an eligible static table and Atlassian Store enabled by an administrator.

- Page edit permission is checked on the server. Readers without that permission do not receive protected values, and the entire column stays out of their table. The table waits for data and permission checks instead of displaying a covering layer.

- Protection also covers columns reading the same field and dependent calculated columns. Fullscreen, filters, grouping, pivot tables, downloads, joins and Ask Rovo use only the data the viewer is allowed to access.

- Existing Incognito tables gain this protection when saved again in Atlassian Store. Earlier page versions, attachments and exported copies are unchanged.

#### A clearer everyday experience

- See the storage location beside pagination with a compact label.

- Consistent editor controls and scrollbars, stable table borders and rounded corners while scrolling, and no flash of Get started when opening Settings.

- Storage settings and guidance are available in English, German and Japanese.

### Version 8.1.0

Simple Tables

Released on September 12, 2026

This release refreshes  **Simple Tables**  with clearer table controls, a more consistent settings editor, and simpler access to getting started and support. The improvements apply to both the  **Simple Table macro**  and the  **Simple Table with Body macro** .

#### Easier to read and navigate

- Refreshed table themes with rounded corners, subtle borders, and a more compact search and filter toolbar.

- Clearer sort direction and priority indicators, more readable nested groups, and consistent date and enum badges. New automatic enum colors use softer backgrounds; saved enum colors are preserved.

- Pagination controls adapt to narrow spaces, with clearer keyboard focus and improved screen-reader announcements.

#### Smoother table setup

- More consistent controls across column, display, and formatting settings, with a compact column list and clearer editor-only indicators.

- Insert a formula example with a click, read long formula previews and errors without truncation, and preview date formatting beside its selector.

- A simplified app welcome page provides guidance for both macros and direct access to documentation and support in English, German, and Japanese.

#### Fixes

- Large pages stay inside the table scroll area, rounded corners clip correctly, and the page-size selector remains available after choosing a size that fits all rows.

- Group and total row colors follow the selected summary background, or inherit column colors when no summary background is set.

- Improved Page Properties selectors and cleared the selected label when switching spaces.

- Removed unwanted scrolling in settings tab headers. Existing custom theme colors are preserved.

### Version 2.1.0

Simple Metadata

Released on September 10, 2026

#### First public release — now on Atlassian Marketplace

Simple Metadata 2.1.0 turns Confluence Cloud pages into structured, validated data. Define a shared schema, capture consistent records where your team works, and bring them together in a report.

#### Define once, reuse across pages

Build reusable schemas with typed fields, required values, validation and defaults. Start from a template and control eligibility with space, label and group permissions.

#### Capture metadata where the work happens

Add the Simple Metadata macro to a page to collect values through a schema-driven form. Choose normal, compact or card layouts and configure field visibility and the on-page history timeline.

#### Turn page records into useful reports

Use the Simple Metadata Report macro to bring entries together with configurable columns and typed filters for indexed fields. Enable search, sorting, grouping, full screen and CSV download for readers.

#### Keep a record as your data evolves

Review entry history and schema revisions, export schemas and data, and preview the impact of schema changes before reconciling existing entries.

### Version 8.0.0

Simple Tables

Released on September 9, 2026

This release introduces  **Join Tables** : combine data from two published Simple Tables on the same Confluence page into one live table, without manually copying rows.

#### New: Join Tables

- Choose  **Join Simple Tables**  as the data source in the Simple Table macro. Browse available tables by page position and column names, inspect their previews, and select the matching column from each source.

- Use an  **Inner join**  to show matching rows only, or a  **Left join**  to keep every row from the first table and add matching data from the second.

- Combine tables created with the  **Simple Table macro**  or the  **Simple Table with Body macro** . Existing joins can also be used as sources, with safeguards against circular references.

- Work with the combined result using normal table features, including sorting, filtering, grouping, calculated columns, and exports.

#### How to get started

- Publish at least two Simple Tables on the same page, then insert a Simple Table macro and choose  **Join Simple Tables** .

- Select the left and right tables, choose their matching columns and join type, then configure the result and publish the page.

- For example, join a project table with an owner directory using a shared owner ID. Choose a Left join to keep projects even when no owner record matches.

#### Before you join

- Joins read the latest published source configuration. Publish changes to the source tables before expecting them in the joined result; pending page-editor changes are not included.

- Empty matching values do not match. Match values must have the same type: a number does not match the same digits stored as text. Multiple matching rows produce multiple result rows.

### Version 7.5.0

Simple Tables

Released on September 9, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 7.4.0

Simple Tables

Released on August 22, 2026

This release makes numeric data easier to understand, colors more consistent with Confluence, column setup easier to navigate, and the app interface available in more Confluence languages.

#### New and improved

- Added a  **Percentage**  number format on a 0–100 scale, with configurable decimal places and an optional progress bar beside the value.

- Added  **Bar color**  controls using the standard Confluence color picker; editors can choose a palette color or inherit the table theme accent.

- Added value-based percentage bars with editable thresholds and red, amber, and green status colors for higher-is-better or lower-is-better metrics.

- Unified Table colors, Column colors, Bar color, and Enum colors with the familiar 21-swatch  **Confluence color palette** .

- Added conservative automatic detection of percentage and currency formats for consistent values imported from CSV, JSON, Excel, native Confluence tables, Confluence Content, and Page Properties.

- Improved the Columns editor for large tables: only one column settings panel is open at a time and its compact header stays visible while scrolling that panel.

- Added  **Fit content**  column width for sizing a column from its longest header, cell, or total value.

- Date columns now use a familiar Confluence-style date pill across imports, live Confluence data, and  **Simple Table with Body** .

- The app interface now follows Confluence in  **English** ,  **German** , and  **Japanese** , with English as the fallback for other languages.

#### Result

- Teams can recognize financial values and progress faster, keep their original numeric values for sorting and reporting, use familiar Confluence colors, configure large tables with less scrolling friction, and work with Simple Tables in more of their preferred Confluence languages.

### Version 7.3.0

Simple Tables

Released on August 15, 2026

This release adds  **live Confluence integrations**  and a more powerful  **Search & Filters**  experience for building focused, current reports directly in Confluence.

#### New in this release

- Added  **Confluence Content**  to create live tables from content found by type, space, label, text, or advanced CQL.

- Added  **Page Properties**  to collect key/value data from Page Properties macros on labelled pages in one Confluence space.

- Added explicit field selection for both integrations, so editors choose the columns that become part of the table.

- Page Properties detects native dates, statuses, numbers, and text conservatively; native statuses retain their Confluence-style appearance.

- Rebuilt the table search bar with type-aware column filters, date suggestions, ranges, empty-value checks, and grouped  **All** / **Any**  conditions connected by  **AND** / **OR** .

- Editors can save a filtered default view and optionally hide the filter controls from readers while keeping the saved filter applied.

#### Improved

- Refined table-header and toolbar controls for clearer, more consistent interactions in the editor and published view.

- Added a clearer in-app notice for sites that need to update to the current major version for the latest compatibility and capabilities.

#### Result

- Teams can turn maintained Confluence content into live, interactive reports and give readers faster ways to find exactly the rows they need.

### Version 7.2.0

Simple Tables

Released on August 15, 2026

Minor version update. The public Marketplace entry does not provide a detailed list of changes.

### Version 7.1.0

Simple Tables

Released on August 9, 2026

This release adds task-permission awareness for native Action Items in  **Simple Table with Body** , clarifying who can update task state from the published table.

#### New in this release

- Task state updates are now explicitly permission-aware: users with Confluence edit permissions can complete and reopen Action Items, while viewers without edit access see task state as read-only.

- Added stricter validation for task interaction requests to prevent cross-item state changes when multiple identical task lists are present.

- Refined permission-aware interactions for due-date-aware Action Items so published state and visibility remain consistent with page-level access controls.

#### Fixed in this release

- Fixed an issue where task interactions could drift from Confluence edit permissions in some mixed-permission environments.

- Fixed task state propagation appearing to apply across tasks with duplicated local identifiers.

- Preserved TODO and DONE state integrity for repeated task columns while keeping canonical text values stable for search and sorting.

#### Result

- Teams can now rely on task behavior that reflects Confluence permission boundaries when using Action Items inside native tables.

### Version 7.0.0

Simple Tables

Released on August 2, 2026

Required permissions changed. Added: read:task:confluence, write:task:confluence.

### Version 6.9.0

Simple Tables

Released on August 1, 2026

This release improves Action Item support in  **Simple Table with Body**  so native Confluence tasks remain faithful and interactive after publishing.

#### New and improved

- Action Items inside native Confluence table cells now keep their interactive checkboxes in the published table.

- Preserved TODO and DONE states, mentions, due dates, links, statuses, and inline text formatting.

- Viewers who can edit the page can complete or reopen an Action Item from the published table; other viewers see its current state as read-only.

- Past due dates now use Confluence-style red text.

#### Fixed in this release

- Fixed an issue where Action Items could be flattened into plain text after publishing.

- Fixed repeated table headings sharing the same internal identity, which could cause one column's task, checkbox state, or date to appear in other columns.

- Ensured a checkbox update applies only to the selected Action Item.

#### Result

- Native task tables remain consistent between the Confluence editor and the published Simple Table with Body view, including tables that reuse the same visible heading across several columns.

### Version 6.8.0

Simple Tables

Released on July 14, 2026

This release improves how users reach Simpleasyty's trust and legal information from inside Simple Tables.

#### Improved in this release

- Updated the in-app Trust Center destination so the Terms of Use opens from its current location in the redesigned Trust Center.

- Aligned the app with the clearer Trust Center structure for security, privacy, compliance, legal, reliability, and platform information.

- Made it easier for teams and evaluators to move from the product to the right public trust resources.

#### Result

- Trust and legal information is easier to discover and navigate from the Simple Tables app page, with a more consistent path into the Simpleasyty Trust Center.

### Version 6.7.0

Simple Tables

Released on June 29, 2026

This release extends Simple Tables to  **Confluence public pages** , helping teams share useful table-based content with a wider audience.

#### New in this release

- Added support for displaying Simple Tables macros on Confluence public pages.

- Shared pages can retain their interactive table experience for visitors without requiring access to the Confluence site.

#### Result

- Teams can publish clearer reports, directories, plans, and other structured content while keeping the sorting, search, formatting, and readability provided by Simple Tables.

### Version 6.6.0

Simple Tables

Released on June 17, 2026

This release improves Excel import reliability for tables that include date or date-time columns.

#### Fixed in this release

- Fixed an issue where Excel date and date-time cells could be imported as numeric serial values instead of dates.

- Preserved valid zero values when importing Excel files.

#### Result

- Excel files with formatted date or date-time columns are easier to import accurately, reducing the need for manual column adjustments after setup.

### Version 6.5.0

Simple Tables

Released on June 16, 2026

This release improves the setup and published rendering experience for  **Simple Table with Body** , especially when editors work with native Confluence tables.

#### New and improved

- Added a  **Preview**  mode selector in the setup screen for Simple Table with Body.

- Editors can switch between the final  **Simple Table**  render and the  **Confluence source**  table stored in the macro body.

- The source preview is read-only, so users can inspect the native table without accidentally editing it in the setup screen.

- The editable source table remains in the Confluence page body, preserving the native Confluence editing workflow.

#### Fixed in this release

- Fixed cells that could appear blank after publishing when their value started like an ordered list item, for example `1. Must Have`.

- Preserved line breaks when a native Confluence table cell contains multiple list items.

#### Result

- Large native Confluence tables are easier to compare against the final Simple Table output before publishing, and list-style cell values render more reliably on published pages.

### Version 6.4.0

Simple Tables

Released on June 1, 2026

This release improves how users find Simple Tables resources from inside Confluence and adds clearer guidance for major-release announcements.

#### New and improved

- The  **Docs** ,  **What's New** , and  **Support**  actions in the table setup preview now open the Simple Tables app page inside Confluence instead of sending users directly to separate external pages.

- Each action opens the matching in-product tab so users can start from one central Simple Tables screen for help, release updates, and support resources.

- The in-app  **What's New**  tab now includes a clear notice that points users to the Simpleasyty website for full product announcements, major-release details, and the latest public updates.

#### Result

- Users get a more consistent navigation path from the macro setup experience, while release communication can still point to the public Simpleasyty website when a major release needs more detail.

### Version 6.3.0

Simple Tables

Released on May 20, 2026

This release improves  **Simple Table with Body** , native Confluence table rendering, setup flows, and product guidance inside Confluence.

#### New and improved

- Native Confluence content such as mentions, statuses, emojis, links, colors, and text effects is preserved more consistently where supported.

- Mentions now render closer to Confluence styling, including highlighted styling when the mentioned user is the current viewer.

- Added better support for property-style tables, where the first column contains field names and the second column contains values.

- Added clearer per-column guidance when mixed value types are detected, including when to use Use first column as field names.

- Added JSON and CSV syntax highlighting in the paste editor.

- Added a new  **Simple Tables**  entry under Apps in Confluence with quick access to Help, Use Cases, What's New, Support, documentation, Marketplace, reviews, and trust/legal resources.

#### Fixed in this release

- Numbers now start left-aligned by default unless a different alignment is selected.

- Fixed dropdown menus being clipped in smaller setup panels or near the bottom of the editor.

- Improved scrolling in Display, Formatting, and Columns setup sections.

- Improved Text appearance and Enum configuration layout in narrow panels.

- Full screen mode is no longer enabled by default.

#### Important

- Mentions are preserved visually inside Simple Table with Body, but they do not trigger Confluence native mention notifications from the macro-rendered table.

#### Result

- Native Confluence tables render more faithfully, setup guidance is clearer, editors get a smoother configuration experience, and users can find Simple Tables resources faster from inside Confluence.

### Version 6.2.0

Simple Tables

Released on May 15, 2026

This release introduces  **Table Colors** , giving teams more control over how tables are presented inside Confluence pages.

#### New in this release

- Added  **Table Colors**  so editors can customize the overall table appearance with clearer visual styling options.

- Added  **Column Colors**  so individual columns can use custom header, cell, and text colors when a table needs stronger visual structure.

- Added documentation for table-level and column-level color configuration.

#### Result

- Teams can make important tables easier to scan, emphasize key columns, and better align table presentation with the surrounding Confluence content.

### Version 6.1.0

Simple Tables

Released on May 7, 2026

This release is a maintenance-focused release that improves table navigation, reorganizes Display settings, and fixes several issues in  **Simple Table with Body** .

#### New and improved

- Added  **Pagination**  so large tables can be split into easier-to-scan pages.

- Reorganized the  **Display**  section to make table controls, viewer actions, and context options easier to find.

#### Fixed in this release

- Native Confluence table colors are now preserved when rendering tables through  **Simple Table with Body** .

- Fixed an issue where native Confluence tables without a header row did not render correctly in  **Simple Table with Body** .

- Fixed an issue where buttons and table changes in  **Simple Table with Body**  were not updated correctly after edits.

- Fixed an issue where adding a sample table for a second time could prevent it from rendering correctly.

#### Result

- Large tables are easier to navigate, Display settings are clearer for editors, and native Confluence table rendering is more reliable in bodied table workflows.

### Version 6.0.0

Simple Tables

Released on May 5, 2026

This release is a major release that expands table analysis, improves large-table navigation, and introduces clearer controls for confidentiality and display behavior.

#### New in this release

- Added  **Pivot Tables** , a new top-level configuration area for summarizing data by rows, columns, and aggregated values.

- Added  **Incognito mode**  for columns so values are shown in the normal table view only to users who can edit the Confluence page.

- Added a  **Confidential label**  option in Display, showing a red label above the table to indicate confidential content.

- Added  **Full screen mode**  as an explicit Display option that page editors can enable when users need a larger focused table view.

#### Formatting and display

- Added strikethrough support in Text appearance.

- Added vertical position controls for column content.

- Added text direction controls, including horizontal and vertical text display.

- Reorganized column settings to better match the actual editing flow: column details, display, aggregations, and column actions.

#### UI improvements

- Simplified the setup experience to reduce friction when configuring tables.

- Updated the interface to feel more integrated with Confluence and more consistent with native page editing patterns.

- Improved labels, grouping, and control placement across Display, Formatting, Columns, and Pivot Tables.

#### Fixes

- Fixed several bugs affecting table configuration, display behavior, and larger-table workflows.

- Improved reliability when working with dense datasets and advanced table configurations.

- Applied general stability improvements and internal cleanup.

#### Important

- This is a major version update. Existing installations may require a Confluence admin to update the app before all Version 6 features are available.

- The confidential label and Incognito mode are visibility features, not access control or encryption features. Use Confluence permissions for data that must be restricted.

### Version 5.3.0

Simple Tables

Released on April 22, 2026

This release is a bug fix release focused on improving reliability across Rovo, bodied tables, sorting, and formatting controls.

#### Fixed in this release

- Fixed an issue where the  **Rovo**  button could fail to work in some supported scenarios.

- Fixed column calculations in  **Simple Table with Body** .

- Fixed an issue where sorting with the Shift key was available but did not behave as expected.

- Fixed an issue where selecting  **Full content**  in Formatting changed the selection state but did not show the selected value in the dropdown after selection.

#### Result

- Rovo actions, bodied table calculations, multi-column sorting, and table height formatting now behave more consistently.

### Version 5.2.0

Simple Tables

Released on April 14, 2026

This release is a bug fix release focused on alignment behavior when creating new columns.

#### Fixed in this release

- Fixed an issue where alignment was not correctly applied when a new column was first created. Alignment is now set correctly from creation, without requiring any later change to the column.

#### Result

- Newly created columns now preserve the expected alignment immediately, making column behavior consistent from the start.

### Version 5.1.0

Simple Tables

Released on April 1, 2026

This release is a bug fix release focused on improving the reliability of newly created calculated columns and the visibility of  **Rovo**  in table previews.

#### Fixed in this release

- Fixed an issue where a calculated column created for the first time in a table would not show results until the table was saved once. Results now appear correctly from the start.

- Fixed an issue where the  **Rovo**  button was not shown in the table preview when it should have been available.

#### Result

- Calculated columns now render results immediately on first creation, and the Rovo action is displayed more reliably in supported preview scenarios.

### Version 5.0.0

Simple Tables

Released on March 28, 2026

This release introduces  **Rovo support**  in Simple Table, giving teams a new way to explore and understand table data directly inside Confluence.

#### New in this release

- Added support for  **Rovo**  in Simple Table.

- Users can now access Rovo from supported table experiences when the feature is available in their Atlassian environment.

- Added documentation for Rovo availability, behavior, and expected visibility conditions.

#### Important

- For existing installations, a  **Confluence admin must update the app to the latest version**  to enable Rovo support.

- Rovo is only shown when it is available in the current Atlassian setup.

- Availability depends on whether Rovo is included and enabled in the instance.

- Confluence administrators may also restrict or disable access from admin settings.

- Because of this, the Rovo option may not appear in every environment.

#### Result

- Teams can explore table content in a more dynamic way and get faster help understanding the data already stored in Simple Table.

### Version 4.7.0

Simple Tables

Released on March 26, 2026

This release is a bug fix release focused on improving the reliability and display behavior of  **Calculated Columns**  in Simple Table for Confluence.

#### Fixed in this release

- Fixed an issue where `0` values could disappear in calculated columns when the result was displayed using enum-based output.

- Fixed an issue where alignment was not correctly applied when a calculated column was first created. Alignment now behaves consistently from creation, without requiring an additional edit to the column.

#### Result

- Calculated columns now display zero values correctly in enum scenarios and apply alignment more consistently from the moment the column is created.

### Version 4.6.0

Simple Tables

Released on March 25, 2026

This release introduces a major expansion of  **Calculated Columns** , allowing teams to build more advanced reporting and operational logic directly inside Simple Table for Confluence.

#### New in this release

- Expanded support for calculated column expressions across aggregation, math, date, string, and utility scenarios.

- Added aggregate functions including `SUM()`, `AVG()`, `MIN()`, `MAX()`, `COUNT()`, and `COUNT_DISTINCT()`.

- Added math functions such as `ROUND()`, `ABS()`, `FLOOR()`, `CEIL()`, and `SQRT()`.

- Added date functions including `TODAY()`, `DAY()`, `MONTH()`, `YEAR()`, `QUARTER()`, and `DAYS_TO()`.

- Added string functions including `LEFT()`, `RIGHT()`, `MID()`, `BEFORE()`, and `AFTER()`.

- Added `NUM()` to support normalization of locale-formatted and currency-formatted values in expressions.

- Improved aggregate expression performance by evaluating shared aggregates once per render.

#### Result

- Teams can now build richer calculated fields for progress tracking, status generation, operational reporting, and data preparation without leaving Confluence.

### Version 4.5.0

Simple Tables

Released on March 22, 2026

This update improves visual consistency and alignment behavior, making Simple Table feel more native to Confluence and more reliable in data-heavy environments.

#### Improvements

- Updated cell padding to better match native Confluence tables, reducing visual friction and ensuring a more consistent experience across pages and teams.

- Footer calculation indicators (SUM, AVG, COUNT, etc.) are now left-aligned by default in numeric columns, improving scanability when working with large datasets.

- Calculation indicators now follow column alignment settings, delivering consistent and predictable rendering across different table configurations.

#### Fixes

- Fixed inconsistencies in table spacing compared to native Confluence tables.

- Resolved edge cases affecting footer calculation alignment in numeric columns.

### Version 4.4.0

Simple Tables

Released on March 3, 2026

This update resolved an edge case affecting link rendering in Text columns.

#### Fixes & Improvements

- Fixed an issue where display text containing brackets could result in duplicated brackets when rendering links.

- Link display text is now treated literally, ensuring correct rendering in all cases.

- Minor internal adjustments to improve link parsing reliability.

### Version 4.3.0

Simple Tables

Released on February 27, 2026

This update introduced a highly requested enhancement for Text columns: automatic link rendering.

#### New Features & Improvements

- Text columns now automatically detect and render links within the cell value.

- Added support for Markdown links, standard HTML anchors, and mixed content.

- Continued internal maintenance and minor optimizations.

### Version 4.2.0

Simple Tables

Released on February 24, 2026

This update focused on maintenance and compatibility improvements to keep Simple Table stable and reliable in Confluence Cloud.

#### Fixes & Improvements

- Improved stability for attachment-based sources in less common Confluence configurations.

- Minor performance improvements for larger datasets.

- Hardening of parsing and validation logic.

- Internal maintenance, cleanup, and dependency updates.

## 2025

### Version 4.1.0

Simple Tables

Released on October 28, 2025

This release focused on data handling improvements, setup refinements, and bug fixes across both Simple Table and Simple Table Bodied.

#### Fixes & Improvements

- Grouping: the row numbering column is now excluded from grouping logic, ensuring cleaner and more predictable grouped tables.

- JSON import: fixed an issue where JSON files containing only nested objects failed to generate columns automatically.

- Table height: adjustments made in Formatting → Table height now behave consistently between Edit and View modes.

- URLs in bodied tables: fixed an issue where URLs inside table cells were not detected when formatted as text.

- Edit data button: added a new  **Edit data**  action in the Settings panel to allow direct edits of data sources without replacing the file or JSON.

- Formulas: fixed a calculation issue affecting simple operations between columns, such as `ColumnA * ColumnB`.

- Support icon: updated the feedback icon to a lifebuoy and linked it directly to the new Simpleasyty Help Center.

### Version 4.0.0

Simple Tables

Released on September 16, 2025

This major release introduced a new Enum data type, a redesigned formatting experience, and additional aggregation capabilities for richer data presentation.

#### New

- Added a new Enum data type with four display styles: Pills, Simple, Colored text, and Raw.

- Added automatic enum detection when repeated values are dominant and the number of distinct values remains low.

- Added support for custom enum options not present in the original source data.

- Introduced the Mode aggregation in both  **Grouping**  and  **Footer aggregations** , shown only when calculation is possible.

#### Formatting

- Renamed the Themes tab to Formatting.

- Combined Layout & Density into a single dropdown for faster configuration.

- Added a new Table height setting with four options:  **Small** ,  **Medium** ,  **Large** , and  **Full content** .

### Version 3.6.0

Simple Tables

Released on August 20, 2025

This hotfix addressed a compatibility issue caused by incorrect MIME types assigned by Confluence in certain file scenarios.

#### Fixes & Improvements

- Added logic to detect and handle incorrectly assigned MIME types from Confluence so affected files now load correctly.

- Improved internal handling to reduce the likelihood of similar issues in future.

### Version 3.5.0

Simple Tables

Released on August 20, 2025

This release improved localized data presentation and strengthened JSON import handling.

#### Fixes & Improvements

- Added support for localized date formatting inside the Simple Table macro.

- Improved attachment handling so pathToFile is respected and JSON keys containing dots are correctly escaped.

- Improved number rendering in the bodied macro for German-language Confluence instances, including formats such as `1.987,65`.

- Fixed minor preview rendering issues reported during testing.

### Version 3.4.0

Simple Tables

Released on August 20, 2025

This release introduced the first version of table themes, giving teams more control over layout and readability.

#### Fixes & Improvements

- Added a new  **Themes**  section with four layout options: Default, Compact, Comfortable, and Striped.

- Improved the preview experience in the setup panel so visual changes can be reviewed before applying them.

- Minor UI refinements for better consistency across browsers.

- Small performance improvements when rendering larger tables.

### Version 3.3.0

Simple Tables

Released on August 6, 2025

This release expanded formatting flexibility and improved behavior in grouped and bodied table scenarios.

#### Fixes & Improvements

- Added support for Confluence-style date formats, including ISO 8601 and localized formats.

- Fixed an issue affecting sorting when grouping was enabled, making grouped tables more reliable.

- Improved change detection in  **Simple Table with Body**  so updates to native Confluence tables are reflected correctly.

- Resolved a bug affecting column reordering for native tables inside the macro.

### Version 3.2.0

Simple Tables

Released on August 6, 2025

This release improved stability and setup clarity, particularly for attachment-based sources and currency handling in bodied tables.

#### Fixes & Improvements

- Added a loading overlay while fetching attachment-based data to provide clearer feedback during initialization.

- Resolved several issues that could result in blank tables or failed data loads when skipping the preview step.

- Fixed currency detection for  **Simple Table Bodied** , ensuring pasted or attached JSON with currency fields is correctly recognized and displayed.

- Added contextual guidance to simplify setup for the  **Simple Table Bodied**  macro.

- Fixed a display issue where the default image was missing in this macro type.

### Version 3.1.0

Simple Tables

Released on August 6, 2025

This release focused on usability refinements and stability improvements across the setup experience.

#### Fixes & Improvements

- Added new icons for feedback and documentation access.

- Improved the paste workflow to prevent empty previews.

- Added a tooltip for the calculated-column icon.

- Updated the bodied macro placeholder with clearer usage guidance.

- Added support for American number formats, including comma thousand separators and period decimal markers.

- Updated the product UI font to  **Manrope** .

- Removed the internal version label from the setup wizard.

- Clarified multiple interface texts to better reflect Excel support.

- Fixed a bug that could cause a blank screen when clearing the source name in calculated columns.

- Improved clarity when selecting the table format during macro insertion.

### Version 3.0.0

Simple Tables

Released on July 26, 2025

This major release introduced foundational product capabilities and key workflow improvements.

#### Fixes & Improvements

- Added support for native Confluence tables using a double-macro approach.

- Introduced row grouping by any column.

- Enabled Excel (XLS) import and export.

- Improved setup continuity by retaining configuration changes between Edit and View modes.

- Added a new entry point for creating columns.

- Improved handling of nested JSON fields with in-product guidance.

- Added a formula marker (ƒ) for calculated columns.

- Introduced a sticky header with fixed scrolling in the setup panel.

- Optimized formula evaluation to run once per column instead of once per row.

- Added a loading spinner while resolving attachment-based sources.

### Version 2.4.0

Simple Tables

Released on July 14, 2025

Introduces calculated columns, access to nested JSON fields and number formatting for currency, decimals and compact values.

### Version 2.3

Simple Tables

Released on June 30, 2025

This release introduced more advanced data modeling options for teams working directly in Confluence.

#### Fixes & Improvements

- Added calculated columns with support for custom formulas such as `ColumnA * 1.21` and nested JSON fields.

- Added richer number formatting options, including Currency, Decimal with custom precision, and Compact numbers.

### Version 2.2

Simple Tables

Released on June 30, 2025

This release significantly expanded the product’s data ingestion and table capabilities.

#### Fixes & Improvements

- Added full support for importing CSV and JSON data via paste, file upload, or Confluence page attachments.

- Introduced core table capabilities including row numbering, column sorting, search, column renaming, column hiding, and CSV export.

- Expanded formula support with MIN, MAX, COUNT, COUNT DISTINCT, SUM, and AVG, all operating securely within Atlassian Cloud infrastructure.

### Version 2.1.0

Simple Tables

Released on June 30, 2025

Initial public release. CSV and JSON imports from uploads, page attachments or paste; column controls, footer aggregation, row numbers, sorting, search and CSV export. This release stores table content and settings in the Confluence page.
