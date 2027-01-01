---
layout: docu
title: Row Lineage
---

Every row created in DuckLake has a row identifier that is unique within its table, which can be queried as the `rowid` virtual column.
The persistent identifier is assigned when the transaction inserting the row commits.
The identifier is preserved when the row is moved between files – for example as part of `UPDATE` and compaction operations.

The `rowid` column can be used to track whether the addition of files actually introduces new rows into DuckLake, or whether the operation is simply moving files around.
This is used internally in the [data change feed]({% link docs/stable/duckdb/advanced_features/data_change_feed.md %}) to differentiate between update operations and delete + insert operations.

## Temporary and Persistent Row IDs

A newly inserted row has a temporary `rowid` until the transaction commits.
To track the row across transactions, read its `rowid` after `COMMIT`.
In this example, the first query returns a temporary identifier and the next two return the same persistent identifier:

```sql
ATTACH 'ducklake:lineage.ducklake' AS my_ducklake;
CREATE TABLE my_ducklake.tbl (i INTEGER);

BEGIN;
INSERT INTO my_ducklake.tbl VALUES (42);
SELECT rowid, i FROM my_ducklake.tbl;
COMMIT;

SELECT rowid, i FROM my_ducklake.tbl;
UPDATE my_ducklake.tbl SET i = 43;
SELECT rowid, i FROM my_ducklake.tbl;
```
