---
layout: docu
title: ducklake_partition_info
---

| Column name      | Column type |             |
| ---------------- | ----------- | ----------- |
| `partition_id`   | `BIGINT`    |             |
| `table_id`       | `BIGINT`    |             |
| `begin_snapshot` | `BIGINT`    |             |
| `branch_id`      | `BIGINT`    |             |

- `partition_id` is a numeric identifier for a partitioning specification. `partition_id` is incremented from `next_catalog_id` in the [`ducklake_id_counter` table]({% link docs/preview/specification/tables/ducklake_id_counter.md %}).
- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `begin_snapshot` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). The partitioning specification is valid *starting with* this snapshot id.
- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `begin_snapshot` refers to.

The snapshot at which a partitioning specification stops being valid is stored in `ducklake_partition_visibility`, one of the [row visibility tables]({% link docs/preview/specification/tables/row_visibility_tables.md %}).
