---
layout: docu
title: ducklake_sort_info
---

The `ducklake_sort_info` table records the version history of sort settings for tables. Each row represents one sort configuration applied to a table, with snapshot-based validity tracking.

| Column name      | Column type |             |
| ---------------- | ----------- | ----------- |
| `sort_id`        | `BIGINT`    |             |
| `table_id`       | `BIGINT`    |             |
| `begin_snapshot` | `BIGINT`    |             |
| `branch_id`      | `BIGINT`    |             |

- `sort_id` is a numeric identifier for a sort configuration. `sort_id` is allocated from `next_catalog_id` in the [`ducklake_id_counter` table]({% link docs/preview/specification/tables/ducklake_id_counter.md %}).
- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `begin_snapshot` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). The sort configuration is valid *starting with* this snapshot id.
- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `begin_snapshot` refers to.

The snapshot at which a sort configuration stops being valid is stored in `ducklake_sort_visibility`, one of the [row visibility tables]({% link docs/preview/specification/tables/row_visibility_tables.md %}).

The expressions associated with a sort configuration are stored in [`ducklake_sort_expression`]({% link docs/preview/specification/tables/ducklake_sort_expression.md %}).
