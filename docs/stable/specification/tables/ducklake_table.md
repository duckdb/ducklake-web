---
layout: docu
title: ducklake_table
---

Each row describes a table for a range of snapshots.
Renaming a table keeps its `table_id` and `table_uuid`, so `table_id` alone cannot serve as the primary key.

For example, renaming a table in snapshot 2 sets `end_snapshot` to 2 on the row with the old name.
The row with the new name has `begin_snapshot` set to 2.
When joining on `table_id`, apply the [snapshot filter]({% link docs/stable/specification/queries.md %}#list-tables) to `ducklake_table` so that only one name matches.

| Column name        | Column type |             |
| ------------------ | ----------- | ----------- |
| `table_id`         | `BIGINT`    |             |
| `table_uuid`       | `UUID`      |             |
| `begin_snapshot`   | `BIGINT`    |             |
| `end_snapshot`     | `BIGINT`    |             |
| `schema_id`        | `BIGINT`    |             |
| `table_name`       | `VARCHAR`   |             |
| `path`             | `VARCHAR`   |             |
| `path_is_relative` | `BOOLEAN`   |             |

- `table_id` is the numeric identifier assigned to a new table from `next_catalog_id` in the [`ducklake_snapshot` table]({% link docs/stable/specification/tables/ducklake_snapshot.md %}).
- `table_uuid` is a UUID that gives a persistent identifier for this table. The UUID is stored here for compatibility with existing lakehouse formats.
- `begin_snapshot` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/stable/specification/tables/ducklake_snapshot.md %}). The row is valid *starting with* this snapshot id.
- `end_snapshot` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/stable/specification/tables/ducklake_snapshot.md %}). The row is valid *up to but not including* this snapshot id. If `end_snapshot` is `NULL`, the row is currently valid.
- `schema_id` refers to a `schema_id` from the `ducklake_schema` table.
- `table_name` is the name of the table, e.g., `my_table`.
- `path` is the `data_path` of the table.
- `path_is_relative` whether the `path` is relative to the [`path`]({% link docs/stable/specification/tables/ducklake_schema.md %}) of the schema (true) or an absolute path (false).
