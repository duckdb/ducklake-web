---
layout: docu
title: ducklake_branch
---

This table defines the branches of the catalog.

| Column name              | Column type |             |
| ------------------------ | ----------- | ----------- |
| `branch_id`              | `BIGINT`    | Primary key |
| `branch_name`            | `VARCHAR`   |             |
| `parent_id`              | `BIGINT`    |             |
| `parent_branch_snapshot` | `BIGINT`    |             |

- `branch_id` is the numeric identifier of the branch. The `main` branch has `branch_id` `0`. A new branch gets an id that is one above the highest `branch_id` ever used, including the ids of dropped branches.
- `branch_name` is the name of the branch, e.g., `dev`.
- `parent_id` refers to the `branch_id` of the branch from which this branch was created. It is `NULL` for `main`.
- `parent_branch_snapshot` refers to the `snapshot_id` of the parent branch from which this branch was created. It is `NULL` for `main`.

A new catalog contains the row `(0, 'main', NULL, NULL)`.

A branch reads its own rows and the rows of its ancestors. For an ancestor, only rows with a snapshot id up to the `parent_branch_snapshot` of its child on the path to the branch are read.

Dropping a branch deletes its row from this table.
