Version 2.0.0 Changes from version 1.0.X
====

## Classes

### `Log`
- There is only a single log instance created, chaining of log instaces is no longer supported
- Form errors are longer handled by the class
- `channel()` is now `section()`
- `getNamespace()` is now `getSection()`
- `report()` is now `debug()`
- `hasError()` no longer is isolated by section

### `Hash`
- Replaced by the new `UpgradeAuthenticator` service
