## Fixed

- `src/Forms/MetaEditorTitleColumn.php`: `handleAction` now returns 403 if the page is missing or `canEdit()` fails. The update writes with raw SQL, so it previously skipped record permission checks.

## ⚠️ Upgrade work still to do

- `src/MetaEditor.php`, `src/Forms/MetaEditorTitleColumn.php`: depend on the optional modules `tractorcow/silverstripe-fluent` and `goldfinch/silverstripe-seo`. Confirm SS6-compatible versions of both are used. Fluent table names (`SiteTree_Localised`) are hard-coded in raw SQL.
