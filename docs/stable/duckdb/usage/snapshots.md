---
layout: docu
title: Snapshots
---

Snapshots represent commits made to DuckLake.
Every snapshot performs a set of changes that alter the state of the database.
Snapshots can create tables, insert or delete data, and alter schemas.

Schema and data changes can only be made to DuckLake using snapshots.
Every set of changes must be accompanied by a snapshot.
Configuration changes are not snapshot-versioned.

## Listing Snapshots

The set of snapshots can be queried using the `snapshots` function. This returns a list of all snapshots visible to the current transaction and their changesets.

```sql
ATTACH 'ducklake:my_ducklake.duckdb' AS my_ducklake;
CREATE TABLE my_ducklake.people (a INTEGER, b VARCHAR);
INSERT INTO my_ducklake.people VALUES (1, 'pedro');
SELECT * FROM my_ducklake.snapshots();
```

<div class="monospace_table"></div>

| snapshot_id | snapshot_time                 | schema_version | changes                        | author | commit_message | commit_extra_info |
| ----------: | ----------------------------- | -------------: | ------------------------------ | ------ | -------------- | ----------------- |
|           0 | 2026-04-10 12:57:02.432386+02 |              0 | {schemas_created=[main]}       | NULL   | NULL           | NULL              |
|           1 | 2026-04-10 12:57:02.439404+02 |              1 | {tables_created=[main.people]} | NULL   | NULL           | NULL              |
|           2 | 2026-04-10 12:57:02.449289+02 |              1 | {inlined_insert=[1]}           | NULL   | NULL           | NULL              |

The `snapshots()` function parses the `changes_made` text in [`ducklake_snapshot_changes`]({% link docs/stable/specification/tables/ducklake_snapshot_changes.md %}) into the `changes` map.
The map keys can differ from the names stored in the catalog.
For example, `changes['tables_created']` returns `[main.people]` for snapshot 1, which records `created_table:"main"."people"`.

Snapshot 2 shows `inlined_insert` because the single row fits within the [data inlining]({% link docs/stable/duckdb/advanced_features/data_inlining.md %}) limit.
If the insert exceeds `data_inlining_row_limit` (10 rows by default), DuckLake records `inserted_into_table:1` for this table.
The `changes` map then shows `{tables_inserted_into=[1]}`.

It is also possible to retrieve the latest snapshot id visible to the current transaction directly with a function.

```sql
FROM my_ducklake.current_snapshot();
```

<div class="monospace_table"></div>

|   id |
| ---: |
|    2 |

The DuckLake extension also provides a function to get the latest snapshot committed through an attached DuckLake catalog. This value is shared by connections using that attachment within the same DuckDB instance.

```sql
FROM my_ducklake.last_committed_snapshot();
```

Which would return the following for the current attachment:

<div class="monospace_table"></div>

|   id |
| ---: |
|    2 |

But after detaching and reattaching, it will return `NULL` until another change is committed:

<div class="monospace_table"></div>

| id   |
| ---- |
| NULL |

## Adding a Commit Message to a Snapshot

An author and commit message can also be added in the context of a transaction. Optionally, you can also add some extra information.

```sql
ATTACH 'ducklake:my_ducklake.duckdb' AS my_ducklake;
CREATE TABLE my_ducklake.people (a INTEGER, b VARCHAR);

-- Begin Transaction
BEGIN;
INSERT INTO my_ducklake.people VALUES (1, 'pedro');
CALL my_ducklake.set_commit_message('Pedro', 'Inserting myself', extra_info => '{''foo'': 7, ''bar'': 10}');
COMMIT;
-- End transaction
```

Query the snapshots:

```sql
SELECT * FROM my_ducklake.snapshots();
```

<div class="monospace_table"></div>

| snapshot_id | snapshot_time                 | schema_version | changes                        | author | commit_message   | commit_extra_info     |
| ----------: | ----------------------------- | -------------: | ------------------------------ | ------ | ---------------- | --------------------- |
|           0 | 2026-04-10 12:57:40.148846+02 |              0 | {schemas_created=[main]}       | NULL   | NULL             | NULL                  |
|           1 | 2026-04-10 12:57:40.155454+02 |              1 | {tables_created=[main.people]} | NULL   | NULL             | NULL                  |
|           2 | 2026-04-10 12:57:40.168217+02 |              1 | {inlined_insert=[1]}           | Pedro  | Inserting myself | {'foo': 7, 'bar': 10} |
