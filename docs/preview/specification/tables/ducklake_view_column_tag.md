---
layout: docu
title: ducklake_view_column_tag
---

View columns can also have tags, which are defined in this table.
View column tags require DuckLake format version 1.1 or later.

| Column name      | Column type |     |
| ---------------- | ----------- | --- |
| `view_id`        | `BIGINT`    |     |
| `column_name`    | `VARCHAR`   |     |
| `begin_snapshot` | `BIGINT`    |     |
| `key`            | `VARCHAR`   |     |
| `value`          | `VARCHAR`   |     |
| `branch_id`      | `BIGINT`    |     |

* `view_id` refers to a `view_id` from the [`ducklake_view` table]({% link docs/preview/specification/tables/ducklake_view.md %}).
* `column_name` is the name of the view column as produced by the view's query, before the view's `column_aliases` are applied. For example, for `CREATE VIEW v (x) AS SELECT id FROM t`, a comment on `x` is stored with `column_name` `id`. View columns are identified by name rather than by a `column_id`.
* `begin_snapshot` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). The tag is valid *starting with* this snapshot id.
* `key` is the tag key and cannot be `NULL`. DuckDB stores SQL comments under the `comment` key.
* `value` is the tag value.
* `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `begin_snapshot` refers to.

The snapshot at which a tag stops being valid is stored in `ducklake_view_column_tag_visibility`, one of the [row visibility tables]({% link docs/preview/specification/tables/row_visibility_tables.md %}).

Replacing a tag ends the previous tag version and creates a new one. Dropping a view ends its column tags. Expiring snapshots removes tag versions that are no longer visible in any retained snapshot.
