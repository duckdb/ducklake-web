---
layout: docu
title: ducklake_column_id_counter
---

This table holds the next column id to allocate for each table. It contains one row per table, which all branches share.

| Column name      | Column type |             |
| ---------------- | ----------- | ----------- |
| `table_id`       | `BIGINT`    |             |
| `next_column_id` | `BIGINT`    |             |

- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `next_column_id` is the next unused `column_id` for the [columns]({% link docs/preview/specification/tables/ducklake_column.md %}) of the table.

A commit that adds columns to a table reads the row of the table and updates it with the value after its allocations.
