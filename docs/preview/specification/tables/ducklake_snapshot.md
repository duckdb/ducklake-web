---
layout: docu
title: ducklake_snapshot
---

This table contains the valid snapshots in a DuckLake.

| Column name       | Column type                |             |
| ----------------- | -------------------------- | ----------- |
| `snapshot_id`     | `BIGINT`                   | Primary key |
| `snapshot_time`   | `TIMESTAMPTZ`              |             |
| `schema_version`  | `BIGINT`                   |             |
| `next_catalog_id` | `BIGINT`                   |             |
| `next_file_id`    | `BIGINT`                   |             |
| `branch_id`       | `BIGINT`                   | Primary key |

- `snapshot_id` is the continuously increasing numeric identifier of the snapshot within its branch. Together with `branch_id`, it forms the primary key and is referred to by various other tables.
- `snapshot_time` is the timestamp at which the snapshot was created.
- `schema_version` is a continuously increasing number that is incremented whenever the schema is changed, e.g., by creating a table. This allows for caching of schema information if only data is changed.
- `next_catalog_id` is a continuously increasing number that describes the next identifier for schemas, tables, views, macros, partitioning specifications, and sort configurations. This is only changed if one of those entries is created, i.e., the schema is changing.
- `next_file_id` is a continuously increasing number that contains the next id for a data file, deletion file, or column name mapping to be added. It is only changed if data is being added or deleted, i.e., not for schema changes. A commit that narrows [table column statistics]({% link docs/preview/specification/tables/ducklake_table_column_stats.md %}) must advance this number even if it creates no files, so cached statistics for older snapshots remain distinguishable.
- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch on which the snapshot was committed, `0` for `main`.

The snapshot ids of a branch continue after the snapshot of its parent from which the branch was created. Two branches can therefore use the same `snapshot_id`.
The ids that the next commit allocates are read from the [`ducklake_id_counter` table]({% link docs/preview/specification/tables/ducklake_id_counter.md %}), which all branches share.

A merge moves the snapshots of the merged branch to the receiving branch, see the [`ducklake_snapshot_remap` table]({% link docs/preview/specification/tables/ducklake_snapshot_remap.md %}). The moved snapshots get new snapshot ids and the `snapshot_time`, `next_catalog_id`, and `next_file_id` of the snapshot that committed the merge.
