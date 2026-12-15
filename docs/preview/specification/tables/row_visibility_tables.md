---
layout: docu
title: Row Visibility Tables
---

The row visibility tables store the snapshot at which a catalog row stops being valid. A row that is still valid has no entry in its visibility table.

Each table is named `ducklake_⟨kind⟩_visibility`{:.language-sql .highlight} and has the following columns, where the key columns identify the row in the catalog table:

| Column name     | Column type |             |
| --------------- | ----------- | ----------- |
| `branch_id`     | `BIGINT`    | Primary key |
| ⟨key columns⟩   |             | Primary key |
| `row_branch_id` | `BIGINT`    | Primary key |
| `row_snapshot`  | `BIGINT`    | Primary key |
| `end_snapshot`  | `BIGINT`    |             |

- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch of the snapshot that `end_snapshot` refers to.
- The key columns have the names and types of the matching columns in the catalog table.
- `row_branch_id` is the `branch_id` of the row in the catalog table.
- `row_snapshot` is the `begin_snapshot` of the row in the catalog table.
- `end_snapshot` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). The row is valid *up to but not including* this snapshot id.

The following visibility tables exist:

| Visibility table                      | Catalog table                                                                                          | Key columns                     |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------- |
| `ducklake_schema_visibility`          | [`ducklake_schema`]({% link docs/preview/specification/tables/ducklake_schema.md %})                   | `schema_id`                     |
| `ducklake_table_visibility`           | [`ducklake_table`]({% link docs/preview/specification/tables/ducklake_table.md %})                     | `table_id`                      |
| `ducklake_view_visibility`            | [`ducklake_view`]({% link docs/preview/specification/tables/ducklake_view.md %})                       | `view_id`                       |
| `ducklake_column_visibility`          | [`ducklake_column`]({% link docs/preview/specification/tables/ducklake_column.md %})                   | `table_id`, `column_id`         |
| `ducklake_partition_visibility`       | [`ducklake_partition_info`]({% link docs/preview/specification/tables/ducklake_partition_info.md %})   | `partition_id`                  |
| `ducklake_sort_visibility`            | [`ducklake_sort_info`]({% link docs/preview/specification/tables/ducklake_sort_info.md %})             | `sort_id`                       |
| `ducklake_macro_visibility`           | [`ducklake_macro`]({% link docs/preview/specification/tables/ducklake_macro.md %})                     | `macro_id`                      |
| `ducklake_tag_visibility`             | [`ducklake_tag`]({% link docs/preview/specification/tables/ducklake_tag.md %})                         | `object_id`, `key`              |
| `ducklake_column_tag_visibility`      | [`ducklake_column_tag`]({% link docs/preview/specification/tables/ducklake_column_tag.md %})           | `table_id`, `column_id`, `key`  |
| `ducklake_view_column_tag_visibility` | [`ducklake_view_column_tag`]({% link docs/preview/specification/tables/ducklake_view_column_tag.md %}) | `view_id`, `column_name`, `key` |
| `ducklake_snapshot_tag_visibility`    | [`ducklake_snapshot_tag`]({% link docs/preview/specification/tables/ducklake_snapshot_tag.md %})       | `tag_name`                      |

For example, the following query returns the schemas that are valid on the `main` branch at a snapshot:

```sql
SELECT schema_id, schema_name
FROM ducklake_schema AS s
WHERE
    s.branch_id = 0 AND
    s.begin_snapshot <= ⟨snapshot_id⟩ AND
    NOT EXISTS (
        SELECT 1
        FROM ducklake_schema_visibility AS vis
        WHERE
            vis.schema_id = s.schema_id AND
            vis.row_branch_id = s.branch_id AND
            vis.row_snapshot = s.begin_snapshot AND
            vis.branch_id = 0 AND
            vis.end_snapshot <= ⟨snapshot_id⟩
    );
```

## `ducklake_inlined_data_visibility`

This table stores the snapshot at which a row of an [inlined data table]({% link docs/preview/specification/tables/ducklake_inlined_data_tables.md %}) is deleted.

| Column name     | Column type |             |
| --------------- | ----------- | ----------- |
| `table_id`      | `BIGINT`    | Primary key |
| `row_id`        | `BIGINT`    | Primary key |
| `row_branch_id` | `BIGINT`    | Primary key |
| `row_snapshot`  | `BIGINT`    | Primary key |
| `branch_id`     | `BIGINT`    | Primary key |
| `end_snapshot`  | `BIGINT`    |             |

- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `row_id` is the `_ducklake_row_id` of the inlined row.
- `row_branch_id` is the `_ducklake_branch_id` of the inlined row.
- `row_snapshot` is the `_ducklake_begin_snapshot` of the inlined row.
- `branch_id` refers to a `branch_id` from the `ducklake_branch` table. It is the branch of the snapshot that `end_snapshot` refers to.
- `end_snapshot` refers to a `snapshot_id` from the `ducklake_snapshot` table. The inlined row is visible *up to but not including* this snapshot id.
