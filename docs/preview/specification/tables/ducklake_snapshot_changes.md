---
layout: docu
title: ducklake_snapshot_changes
---

This table lists changes that happened in a snapshot for easier conflict detection.

| Column name         | Column type |             |
| ------------------- | ----------- | ----------- |
| `snapshot_id`       | `BIGINT`    | Primary key |
| `changes_made`      | `VARCHAR`   |             |
| `author`            | `VARCHAR`   |             |
| `commit_message`    | `VARCHAR`   |             |
| `commit_extra_info` | `VARCHAR`   |             |
| `branch_id`         | `BIGINT`    | Primary key |

The `ducklake_snapshot_changes` table contains a summary of changes made by a snapshot. This table is used during [Conflict Resolution]({% link docs/preview/duckdb/advanced_features/conflict_resolution.md %}) to quickly find out if two snapshots have conflicting changesets.

- `snapshot_id` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). Together with `branch_id`, it forms the primary key.
- `changes_made` is a comma-separated list of high-level changes made by the snapshot. The values that are contained in this list have the following format:
    - `created_schema:⟨schema_path⟩`{:.language-sql .highlight}: the snapshot created a schema with the given path.
    - `created_table:⟨schema_path⟩.⟨table_name⟩`{:.language-sql .highlight}: the snapshot created a table with the given name.
    - `created_view:⟨schema_path⟩.⟨view_name⟩`{:.language-sql .highlight}: the snapshot created a view with the given name.
    - `created_scalar_macro:⟨schema_path⟩.⟨macro_name⟩`{:.language-sql .highlight}: the snapshot created a scalar macro.
    - `created_table_macro:⟨schema_path⟩.⟨macro_name⟩`{:.language-sql .highlight}: the snapshot created a table macro.
    - `inserted_into_table:⟨table_id⟩`{:.language-sql .highlight}: the snapshot inserted data into the given table.
    - `deleted_from_table:⟨table_id⟩`{:.language-sql .highlight}: the snapshot deleted data from the given table.
    - `delete_attempted_on_table:⟨table_id⟩`{:.language-sql .highlight}: a transaction on a branch other than `main` ran a `DELETE` on the given table that removed no rows. A merge checks these entries against the inserts of the branch it merges into.
    - `compacted_table:⟨table_id⟩`{:.language-sql .highlight}: the snapshot ran a compaction operation on the given table. Written only by older DuckLake versions.
    - `merge_adjacent:⟨table_id⟩`{:.language-sql .highlight}: the snapshot merged adjacent files of the given table.
    - `rewrite_delete:⟨table_id⟩`{:.language-sql .highlight}: the snapshot rewrote files to remove deleted rows.
    - `inlined_insert:⟨table_id⟩`{:.language-sql .highlight}: the snapshot inserted inlined rows.
    - `inlined_delete:⟨table_id⟩`{:.language-sql .highlight}: the snapshot recorded inlined deletions.
    - `inline_flush:⟨table_id⟩`{:.language-sql .highlight}: the snapshot flushed inlined data.
    - `dropped_schema:⟨schema_id⟩`{:.language-sql .highlight}: the snapshot dropped the given schema.
    - `dropped_table:⟨table_id⟩`{:.language-sql .highlight}: the snapshot dropped the given table.
    - `dropped_view:⟨view_id⟩`{:.language-sql .highlight}: the snapshot dropped the given view.
    - `dropped_scalar_macro:⟨macro_id⟩`{:.language-sql .highlight}: the snapshot dropped a scalar macro.
    - `dropped_table_macro:⟨macro_id⟩`{:.language-sql .highlight}: the snapshot dropped a table macro.
    - `altered_table:⟨table_id⟩`{:.language-sql .highlight}: the snapshot altered the given table.
    - `altered_view:⟨view_id⟩`{:.language-sql .highlight}: the snapshot altered the given view.
    - `created_tag:⟨tag_name⟩`{:.language-sql .highlight}: the snapshot created a [snapshot tag]({% link docs/preview/specification/tables/ducklake_snapshot_tag.md %}) with the given name.
    - `dropped_tag:⟨tag_name⟩`{:.language-sql .highlight}: the snapshot dropped the snapshot tag with the given name.
    - `created_branch:⟨branch_name⟩`{:.language-sql .highlight}: the snapshot created a [branch]({% link docs/preview/specification/tables/ducklake_branch.md %}) with the given name.
    - `dropped_branch:⟨branch_name⟩`{:.language-sql .highlight}: the snapshot dropped the branch with the given name.
    - `merged_branch:⟨branch_name⟩`{:.language-sql .highlight}: the snapshot merged the branch with the given name into the branch of the snapshot. The ids that the snapshots of the merged branch received are stored in the [`ducklake_snapshot_remap` table]({% link docs/preview/specification/tables/ducklake_snapshot_remap.md %}).
    - `expired_snapshot:⟨snapshot_id⟩`{:.language-sql .highlight}: the snapshot expired the given snapshot.
- `author` is the author of the snapshot.
- `commit_message` is the commit message associated with the snapshot.
- `commit_extra_info` contains extra information regarding the commit.
- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot.

> Names are written in quoted-format using SQL-style escapes, i.e., the name `this "table" contains quotes` is written as `"this ""table"" contains quotes"`.

Schema paths include all parent schema names, without the catalog name. For example, a table in a nested schema is recorded as `created_table:"sales"."europe"."orders"`.

Snapshot expiration keeps rows in `ducklake_snapshot_changes` after removing the corresponding rows from `ducklake_snapshot`.
The expiration itself is committed as a new snapshot that lists the expired snapshots.

Dropping, merging, or resetting a branch inserts a row with the next `snapshot_id` of that branch and `changes_made` set to `NULL`.
A concurrent commit on that branch then fails on the primary key.
The other rows of the branch are kept, so `branch_id` can refer to a branch that no longer has a row in the `ducklake_branch` table.
A merge also copies the rows of the merged branch to the receiving branch under their new snapshot ids.
