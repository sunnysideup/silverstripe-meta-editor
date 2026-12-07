# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Silverstripe 4 and 5 are no longer supported. Update `composer.json` constraints:

| Package | Before | After |
|---|---|---|
| `silverstripe/framework` | `^4.0 \|\| ^5.0` | `^6.0` |
| `silverstripe/vendor-plugin` | `^1.0 \|\| ^2.0` | `^3.0` |

Projects staying on SS4/SS5 must pin to the previous release of this module.

## Optional module dependencies

**🚨 CRITICAL REVIEW REQUIRED: `src/MetaEditor.php` and `src/Forms/MetaEditorTitleColumn.php` integrate with the optional modules `tractorcow/silverstripe-fluent` and `goldfinch/silverstripe-seo`. They are optional and only listed under `suggest` in `composer.json`. If you use them, confirm that SS6-compatible versions are installed in your project.**

**🚨 CRITICAL REVIEW REQUIRED: Fluent table names (e.g. `SiteTree_Localised`) are hard-coded in raw SQL (the record ID and locale are now cast/escaped). Verify they still match your Fluent version's schema, and test saving on a localised site.**

## Other

- `.gitignore` now ignores `.agents/`. No action required.
- `composer.json` was reformatted (2-space indentation). No functional change.
