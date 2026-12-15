---
layout: docu
title: ducklake_id_counter
---

This table holds the next ids to allocate. It contains a single row, which all branches share.

| Column name       | Column type |             |
| ----------------- | ----------- | ----------- |
| `next_catalog_id` | `BIGINT`    |             |
| `next_file_id`    | `BIGINT`    |             |

- `next_catalog_id` is the next unused identifier for schemas, tables, views, macros, partitions, and sort configurations.
- `next_file_id` is the next unused identifier for data files, delete files, and column mappings.

A commit that allocates ids reads this row and updates it with the values after its allocations. A new catalog contains the row `(1, 0)`.
