# Local Compose overrides

Place personal Docker Compose override files in this directory, then enable
them with `admin/configure add local/compose/<file>.yml`.

The parent `local/` directory is intentionally ignored so machine-specific
settings and secrets are not committed. This tracked README keeps the
documented `local/compose/` path available after a fresh clone without
tracking those private override files.

See the [memory settings example](../../README.md#modify-memory-settings) for
a complete override file.
