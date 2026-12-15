---
layout: docu
title: Introduction
---

This page contains the specification for the DuckLake format, version 2.0.

## Building Blocks

DuckLake requires two main components:

* **Catalog database:** DuckLake requires a database that supports transactions and primary key constraints as defined by the [SQL-92 standard](https://en.wikipedia.org/wiki/SQL-92).
* **Data storage:** The DuckLake specification requires a storage component for storing the data in [Parquet format](https://parquet.apache.org/docs/file-format/).

### Catalog Database

DuckLake uses SQL tables and queries to define the catalog information (metadata, statistics, etc.).
This specification explains the schema and semantics of these:

* [Data Types]({% link docs/preview/specification/data_types.md %})
* [Queries]({% link docs/preview/specification/queries.md %})
* [Tables]({% link docs/preview/specification/tables/overview.md %})

If you are reading this specification for the first time,
we recommend starting with the [“Queries” page]({% link docs/preview/specification/queries.md %}),
which introduces the queries used by DuckLake.

In DuckDB, attaching a 1.0 or 1.1 catalog with `AUTOMATIC_MIGRATION TRUE` migrates it to 2.0.
Without this option, the catalog keeps its version.
The migration moves the `end_snapshot` values of the catalog rows to the [row visibility tables]({% link docs/preview/specification/tables/row_visibility_tables.md %}).
It moves the `begin_snapshot` and `end_snapshot` values of data files and delete files to the [`ducklake_file_visibility`]({% link docs/preview/specification/tables/ducklake_file_visibility.md %}) and [`ducklake_delete_file_visibility`]({% link docs/preview/specification/tables/ducklake_delete_file_visibility.md %}) tables.
It also adds the `branch_id` columns and the tables for branches, snapshot tags, and id counters.
Inlined data must be flushed before the migration.
A 1.0 catalog is first migrated to 1.1.

### Data Storage

DuckLake uses [Parquet](https://parquet.apache.org/docs/file-format/) files to represent its tables.
These files can be stored in [object storage (blob storage)](https://en.wikipedia.org/wiki/Object_storage), block storage, or file storage.
