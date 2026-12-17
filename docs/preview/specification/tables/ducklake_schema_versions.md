---
layout: docu
title: ducklake_schema_versions
---

This table contains the schema versions for a range of snapshots. It is necessary to compact files with different schemas.

| Column name      | Column type |     |
| ---------------- | ----------- | --- |
| `begin_snapshot` | `BIGINT`    |     |
| `schema_version` | `BIGINT`    |     |
| `table_id`       | `BIGINT`    |     |
| `branch_id`      | `BIGINT`    |     |

- `begin_snapshot` refers to a `snapshot_id` in the `ducklake_snapshot` table.
- `schema_version` identifies the table's column schema version.
- `table_id` refers to the id of the table, allowing to track the schema changes per table.
- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `begin_snapshot` refers to.
