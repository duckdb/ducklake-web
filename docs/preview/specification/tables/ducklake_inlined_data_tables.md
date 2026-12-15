---
layout: docu
title: ducklake_inlined_data_tables
---

This table links DuckLake table schemas with [inlined data tables]({% link docs/preview/duckdb/advanced_features/data_inlining.md %}).

| Column name       | Column type |             |
| ----------------- | ----------- | ----------- |
| `table_id`        | `BIGINT`    |             |
| `table_name`      | `VARCHAR`   |             |
| `schema_version`  | `BIGINT`    |             |

- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `table_name` is a string that names the data table for inlined data.
- `schema_version` identifies the table schema version in the [`ducklake_schema_versions` table]({% link docs/preview/specification/tables/ducklake_schema_versions.md %}).

Inlined data tables are named `ducklake_inlined_data_⟨table_id⟩_⟨schema_version⟩`{:.language-sql .highlight}. They start with the `BIGINT` system columns `_ducklake_row_id` and `_ducklake_begin_snapshot`, followed by the user columns and the `BIGINT` system column `_ducklake_branch_id`. These columns store the logical row id, the snapshot in which the row becomes visible, and the branch of that snapshot.

The snapshot in which an inlined row stops being visible is stored in the [`ducklake_inlined_data_visibility` table]({% link docs/preview/specification/tables/row_visibility_tables.md %}#ducklake_inlined_data_visibility).

Top-level user column names starting with `_ducklake_` are reserved, ignoring case. Names such as `row_id`, `begin_snapshot`, and `branch_id` are allowed as user columns.

Inlined deletion tables are named `ducklake_inlined_delete_⟨table_id⟩`{:.language-sql .highlight}. They have the `BIGINT` columns `file_id`, `row_id`, `begin_snapshot`, and `branch_id`. Their `row_id` is a position within a Parquet data file.

[Snapshot expiration]({% link docs/preview/duckdb/maintenance/expire_snapshots.md %}) removes inlined row versions that no retained snapshot needs.
