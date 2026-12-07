# Breaking changes: 5 -> main

Compared: `5` (aed40b1) -> `main` (64c547e), generated 2026-12-07.

## Summary

`main` requires Silverstripe framework ^6.3.10 and drops support for framework 4 and 5.

## Breaking changes

### PHP

- `Sunnysideup\ExportAllFromModelAdmin\Api\AllFields::$exportFieldLabelsExclude` now defaults to `['forTemplate']` instead of an empty array. Exports no longer include a `forTemplate` column. Subclasses that override the property are unaffected. If you relied on that column, remove it from the exclude list in your subclass.
- `ExportAllCustomButton` now uses the `league/csv` 9.x+ API (`Writer::from()` and the `Bom::Utf8` enum). This is the library's own API, which framework 6 pulls in. Code that extends the button and uses `Writer::createFromFileObject()` or `Writer::BOM_UTF8` should be updated to the new API (unconfirmed).

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Sites on framework 4 or 5 cannot install this branch. Upgrade the site to Silverstripe 6 first. This also raises the minimum PHP version to whatever framework 6 requires.
