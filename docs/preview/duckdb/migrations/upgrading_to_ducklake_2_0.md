---
layout: docu
title: Upgrading to DuckLake 2.0
---

DuckLake 2.0 can read and write version 1.0 and 1.1 catalogs without migrating them.
Upgrading the extension does not automatically change an existing catalog.

> Development builds of DuckLake 2.0 label the 2.0 catalog format as version `2.0-dev1`.

## Migrating a Catalog

Before migrating, [back up the catalog and its data files]({% link docs/preview/duckdb/guides/backups_and_recovery.md %}) and ensure all clients support DuckLake 2.0.

The migration does not convert [inlined data]({% link docs/preview/duckdb/advanced_features/data_inlining.md %}).
First attach the catalog at its current version and flush the inlined data:

```sql
ATTACH 'ducklake:my_ducklake.ducklake' AS my_ducklake;
CALL ducklake_flush_inlined_data('my_ducklake');
DETACH my_ducklake;
```

`ducklake_flush_inlined_data` skips tables that have [`auto_compact`]({% link docs/preview/duckdb/usage/configuration.md %}) set to `false`.
Enable the option for these tables before flushing and restore it afterwards.

Then attach the catalog with `AUTOMATIC_MIGRATION` enabled:

```sql
ATTACH 'ducklake:my_ducklake.ducklake' AS my_ducklake (AUTOMATIC_MIGRATION true);
```

This requires write access to the metadata database, including permission to alter its tables.
For PostgreSQL, use the owner of the metadata tables.
We can check the resulting version with:

```sql
SELECT value FROM my_ducklake.options() WHERE option_name = 'version';
```

The result is `2.0-dev1`.
Subsequent attachments can omit `AUTOMATIC_MIGRATION`. A migrated catalog cannot be downgraded.

To migrate a 1.0 catalog to version 1.1 instead, also specify `DUCKLAKE_VERSION '1.1'`.

## Keeping a Catalog at Version 1.0 or 1.1

Attach an existing catalog without requesting migration to keep its version.
To create a new catalog at an older version, specify:

```sql
ATTACH 'ducklake:compatible.ducklake' AS compatible_ducklake (DUCKLAKE_VERSION '1.1');
```

Otherwise, new catalogs use version 2.0.
The global `ducklake_default_version` setting supplies the version of new catalogs when `DUCKLAKE_VERSION` is omitted.
It does not change the version of existing catalogs.
Use `RESET ducklake_default_version;` to clear it.
Requesting a newer version for an existing catalog also requires `AUTOMATIC_MIGRATION true`.

Branches and snapshot tags require DuckLake format version 2.0.
Features such as [nested schemas]({% link docs/preview/duckdb/advanced_features/nested_schemas.md %}) and the `"NULL"` type require DuckLake format version 1.1 or later.

> Pinning the catalog format does not pin the DuckDB metadata file's storage version. DuckLake opens a DuckDB metadata file with the latest storage version of the running DuckDB, so any write from a newer DuckDB release can make the file unreadable by older DuckDB clients. Use the same DuckDB release for every client that opens the file, or use a PostgreSQL or SQLite catalog.

## Migration Errors

If an inlined data table or an inlined deletion table still holds rows, the migration fails with an error like the following:

```console
Invalid Input Error:
Cannot migrate this DuckLake catalog: inlined data table ducklake_inlined_data_1_1 holds rows and the migration to 2.0 converts no inlined rows. Attach the catalog at its current version, run CALL ducklake_flush_inlined_data('my_ducklake') and attach again with the migration
```

Flush the inlined data as shown above.
If the error names a dropped table, its inlined rows are kept for time travel.
In that case, [expire the snapshots]({% link docs/preview/duckdb/maintenance/expire_snapshots.md %}) that read the table before migrating.

Catalogs from before 1.0 and catalogs labeled `1.1-dev1` require migration even for read-only use.
`DUCKLAKE_VERSION '1.1-dev1'` is not accepted.
Migrate through a writable attachment first.
A catalog from before 1.0 that holds inlined rows cannot be attached at its current version.
Migrate it to version 1.1 first, flush the inlined data, and then migrate to 2.0:

```sql
ATTACH 'ducklake:old_ducklake.ducklake' AS old_ducklake (AUTOMATIC_MIGRATION true, DUCKLAKE_VERSION '1.1');
CALL ducklake_flush_inlined_data('old_ducklake');
DETACH old_ducklake;
ATTACH 'ducklake:old_ducklake.ducklake' AS old_ducklake (AUTOMATIC_MIGRATION true);
```

See [Troubleshooting]({% link docs/preview/duckdb/guides/troubleshooting.md %}) for version-mismatch errors.

Version 1.1 reserves column names beginning with `_ducklake_`.
If migration reports a collision with an inlined table's system columns, attach the 1.0 catalog without migration, rename the user column, and run `CALL ducklake_flush_inlined_data('my_ducklake');` before detaching and retrying migration.
