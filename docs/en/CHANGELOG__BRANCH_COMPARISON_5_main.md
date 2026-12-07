# Breaking changes: 5 -> main

Compared: `5` (daf3ad7) -> `main` (ba8c484), generated 2026-12-07.

## Summary

The `main` branch only supports Silverstripe framework 6 and Elemental 6. Support for framework 4/5 and Elemental 4/5 was dropped.

## Breaking changes

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Sites on Silverstripe 4 or 5 can no longer install this branch. Upgrade the project to Silverstripe 6 (at least 6.3.10) first.
- `dnadesign/silverstripe-elemental` constraint changed from `^4.0 || ^5.0` to `^6.0`. Upgrade Elemental to 6.x before switching.
