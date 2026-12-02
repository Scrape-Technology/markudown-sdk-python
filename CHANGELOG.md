# Changelog

## 0.3.0

### Breaking
- `rank()` removed from `MarkUDown` and `AsyncMarkUDown`: the `/api/rank` endpoint no longer exists.

### Changed
- `search()`: the `engine` argument is deprecated and ignored (no longer sent). The service picks
  the search source itself. Existing calls that pass `engine=` keep working.
