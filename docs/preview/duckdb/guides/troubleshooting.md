---
layout: docu
title: Troubleshooting
---

This guide explains how to troubleshoot certain issues with DuckLake.
Besides the issues described on this page, see also the [“Unsupported Features” page]({% link docs/preview/duckdb/unsupported_features.md %}).

## Connecting to an Older DuckLake

An existing 1.0 or 1.1 catalog can be used without migration.
If you request a newer `DUCKLAKE_VERSION` for that catalog without enabling migration, you get the following error message:

```console
Invalid Input Error:
DuckLake catalog version mismatch: catalog version is 1.1, but the extension requires version 2.0-dev1. To automatically migrate, set AUTOMATIC_MIGRATION to TRUE when attaching.
```

To work around this, add the `AUTOMATIC_MIGRATION` flag to the `ATTACH` command:

```sql
ATTACH 'ducklake:my_ducklake.ducklake' AS my_ducklake (AUTOMATIC_MIGRATION true);
```

The migration to 2.0 requires that inlined data is flushed first, see [“Upgrading to DuckLake 2.0”]({% link docs/preview/duckdb/migrations/upgrading_to_ducklake_2_0.md %}).

## Connecting to a Read-Only DuckLake

Read-only 1.0 and 1.1 catalogs can be attached without migration.
If you try to migrate a read-only catalog, you get the following error message:

```console
Invalid Input Error:
Cannot write to "my_ducklake", which is attached in read-only mode
```

Catalogs from before 1.0 and catalogs labeled `1.1-dev1` must be migrated before use, including read-only use.
Migrate a writable copy of the catalog, then attach the migrated copy in read-only mode.
See [“Upgrading to DuckLake 2.0”]({% link docs/preview/duckdb/migrations/upgrading_to_ducklake_2_0.md %}) for details.

## Requesting an Older Catalog Version

Requesting version 1.1 for a catalog at version 2.0, for example one that has already been migrated, produces the following error:

```console
Invalid Input Error:
DuckLake catalog version is '2.0-dev1', which is newer than the requested version '1.1'. Cannot downgrade a DuckLake catalog.
```

Remove `DUCKLAKE_VERSION '1.1'` from `ATTACH`.
