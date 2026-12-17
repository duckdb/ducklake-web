---
layout: docu
title: ducklake_column_tag
---

Columns can also have tags, those are defined in this table.

| Column name      | Column type |             |
| ---------------- | ----------- | ----------- |
| `table_id`       | `BIGINT`    |             |
| `column_id`      | `BIGINT`    |             |
| `begin_snapshot` | `BIGINT`    |             |
| `key`            | `VARCHAR`   |             |
| `value`          | `VARCHAR`   |             |
| `branch_id`      | `BIGINT`    |             |

- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `column_id` refers to a `column_id` from the [`ducklake_column` table]({% link docs/preview/specification/tables/ducklake_column.md %}).
- `begin_snapshot` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). The tag is valid *starting with* this snapshot id.
- `key` is an arbitrary key string. The key can't be `NULL`.
- `value` is the arbitrary value string.
- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `begin_snapshot` refers to.

The snapshot at which a tag stops being valid is stored in `ducklake_column_tag_visibility`, one of the [row visibility tables]({% link docs/preview/specification/tables/row_visibility_tables.md %}).

Dropping a column ends its active tag versions, including tags on child fields. Tags on view columns are stored in [`ducklake_view_column_tag`]({% link docs/preview/specification/tables/ducklake_view_column_tag.md %}).
