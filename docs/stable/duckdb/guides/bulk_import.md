---
layout: docu
title: Bulk Import
---

You can load files directly into DuckLake or collect rows in a temporary table before inserting them.

## Importing Files

Attach a DuckLake catalog and create two example files.

```sql
ATTACH 'ducklake:my_ducklake.ducklake' AS my_ducklake;
COPY (SELECT i AS id FROM range(100) t(i)) TO 'first.csv' (HEADER);
COPY (SELECT i AS id FROM range(100, 200) t(i)) TO 'second.parquet';
```

Create a table from the CSV file, then append the rows from the Parquet file with `COPY`.

```sql
CREATE TABLE my_ducklake.tbl AS FROM 'first.csv';
COPY my_ducklake.tbl FROM 'second.parquet';
```

> To register compatible Parquet files without copying them, use [`ducklake_add_data_files`]({% link docs/stable/duckdb/metadata/adding_files.md %}).
> DuckLake takes ownership of the registered files.

## Inserting Rows from a Client

> Warning DuckDB's Python `executemany()` and JDBC `PreparedStatement.executeBatch()` execute a single-row `INSERT` once per parameter set, even within one transaction.
> This can create many small Parquet files when [data inlining]({% link docs/stable/duckdb/advanced_features/data_inlining.md %}) is disabled.

You can use these methods or the DuckDB Appender to populate a temporary table.
Then insert all rows into DuckLake with one statement.
This example uses `VALUES` to populate the staging table and converts the IDs to integers during the import.

```sql
CREATE TEMP TABLE staging (id VARCHAR);
INSERT INTO staging VALUES ('200'), ('201'), ('202');
INSERT INTO my_ducklake.tbl SELECT CAST(id AS BIGINT) FROM staging;
```
