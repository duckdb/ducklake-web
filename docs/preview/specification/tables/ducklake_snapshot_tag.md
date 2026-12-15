---
layout: docu
title: ducklake_snapshot_tag
---

This table defines snapshot tags, which give a name to a snapshot.

| Column name          | Column type   |             |
| -------------------- | ------------- | ----------- |
| `tag_name`           | `VARCHAR`     |             |
| `snapshot_id`        | `BIGINT`      |             |
| `begin_snapshot`     | `BIGINT`      |             |
| `expires_at`         | `TIMESTAMPTZ` |             |
| `branch_id`          | `BIGINT`      |             |
| `snapshot_branch_id` | `BIGINT`      |             |

- `tag_name` is the name of the tag, e.g., `v1`.
- `snapshot_id` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). This is the snapshot that the tag names.
- `begin_snapshot` refers to a `snapshot_id` from the `ducklake_snapshot` table. The tag exists *starting with* this snapshot id.
- `expires_at` is the time after which the tag no longer protects its snapshot from expiration. If it is `NULL`, the tag never expires.
- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `begin_snapshot` refers to.
- `snapshot_branch_id` refers to a `branch_id` from the `ducklake_branch` table. It is the branch of the snapshot that `snapshot_id` refers to.

The snapshot at which a tag stops being valid is stored in `ducklake_snapshot_tag_visibility`, one of the [row visibility tables]({% link docs/preview/specification/tables/row_visibility_tables.md %}).

Snapshot expiration keeps a snapshot that is named by a tag, unless the tag's `expires_at` has passed.
