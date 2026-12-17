---
layout: docu
title: ducklake_file_visibility
---

This table stores the snapshots at which a data file becomes part of a table and stops being part of it.

| Column name    | Column type |             |
| -------------- | ----------- | ----------- |
| `branch_id`    | `BIGINT`    | Primary key |
| `table_id`     | `BIGINT`    |             |
| `data_file_id` | `BIGINT`    | Primary key |
| `snapshot_id`  | `BIGINT`    |             |
| `is_delete`    | `BOOLEAN`   | Primary key |

- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `snapshot_id` refers to.
- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `data_file_id` refers to a `data_file_id` from the [`ducklake_data_file` table]({% link docs/preview/specification/tables/ducklake_data_file.md %}).
- `snapshot_id` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}).
- `is_delete` defines the kind of event. If `false`, the file is part of the table *starting with* this snapshot id. If `true`, the file is part of the table *up to but not including* this snapshot id.

A file is part of a table at a snapshot if it has an add event at or before the snapshot and no delete event at or before the snapshot.
For a partial data file, the add event has the earliest snapshot that the file contains.
