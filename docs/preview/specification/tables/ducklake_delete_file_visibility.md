---
layout: docu
title: ducklake_delete_file_visibility
---

This table stores the snapshots at which a delete file becomes valid and stops being valid.

| Column name      | Column type |             |
| ---------------- | ----------- | ----------- |
| `branch_id`      | `BIGINT`    | Primary key |
| `table_id`       | `BIGINT`    |             |
| `delete_file_id` | `BIGINT`    | Primary key |
| `snapshot_id`    | `BIGINT`    |             |
| `is_delete`      | `BOOLEAN`   | Primary key |

- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `snapshot_id` refers to.
- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `delete_file_id` refers to a `delete_file_id` from the [`ducklake_delete_file` table]({% link docs/preview/specification/tables/ducklake_delete_file.md %}).
- `snapshot_id` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}).
- `is_delete` defines the kind of event. If `false`, the delete file is valid *starting with* this snapshot id. If `true`, the delete file is valid *up to but not including* this snapshot id.

A delete file is valid at a snapshot if it has an add event at or before the snapshot and no delete event at or before the snapshot.
For a partial delete file, the add event has the earliest deletion snapshot that the file contains.

A branch can add its own delete file for a data file that already has a delete file on an ancestor. The delete file of the ancestor gets no delete event on the branch. A reader of the branch uses the delete file of the branch, which contains the earlier deletions with their snapshot ids. Its add event can therefore be later than its earliest deletion snapshot.
