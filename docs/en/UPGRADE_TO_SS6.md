# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Silverstripe 4 and 5 are no longer supported. Update `composer.json` constraints:

| Package | Before | After |
|---|---|---|
| `silverstripe/framework` | `^4.0 \|\| ^5.0` | `^6.0` |
| `silverstripe/vendor-plugin` | `^1.0 \|\| ^2.0` | `^3.0` |

Projects staying on SS4/SS5 must pin to the previous release of this module.

## Optional module dependencies

**🚨 CRITICAL REVIEW REQUIRED: `src/MetaEditor.php` and `src/Forms/MetaEditorTitleColumn.php` integrate with the optional modules `tractorcow/silverstripe-fluent` and `goldfinch/silverstripe-seo`. These are not declared in `composer.json`. Confirm that SS6-compatible versions of both are installed in your project.**

**🚨 CRITICAL REVIEW REQUIRED: Fluent table names (e.g. `SiteTree_Localised`) are hard-coded in raw SQL. Verify they still match your Fluent version's schema, and test saving on a localised site.**

## Security

⚠️ **BREAKING CHANGE (behavioural):** `MetaEditorTitleColumn::handleAction()` now enforces record permissions. Previously the update was written with raw SQL and skipped permission checks.

- The request returns `403 Permission denied` if the page does not exist or `canEdit()` returns `false` for the current member.
- Users who previously could save meta edits via the grid without edit rights on a page will now be refused. Review any custom `canEdit()` implementations on your page types.

## Other

- `.gitignore` now ignores `.agents/`. No action required.
- `composer.json` was reformatted (2-space indentation). No functional change.
