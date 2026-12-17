---
layout: docu
title: ducklake_snapshot_remap
---

This table records the snapshot ids that the snapshots of a merged branch received on the branch into which they were merged.

| Column name         | Column type |             |
| ------------------- | ----------- | ----------- |
| `branch_id`         | `BIGINT`    | Primary key |
| `merge_snapshot_id` | `BIGINT`    |             |
| `old_branch_id`     | `BIGINT`    |             |
| `old_snapshot_id`   | `BIGINT`    |             |
| `new_snapshot_id`   | `BIGINT`    | Primary key |

- `branch_id` refers to a `branch_id` from the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}). It is the branch that received the snapshots, `0` for `main`.
- `merge_snapshot_id` refers to a `snapshot_id` from the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). It is the snapshot of the receiving branch that committed the merge and that lists `merged_branch` in the [`ducklake_snapshot_changes` table]({% link docs/preview/specification/tables/ducklake_snapshot_changes.md %}).
- `old_branch_id` is the `branch_id` that the merged branch had. The merge deletes the row of this branch from the `ducklake_branch` table.
- `old_snapshot_id` is the `snapshot_id` that the snapshot had on the merged branch.
- `new_snapshot_id` is the `snapshot_id` that the snapshot has on the receiving branch. Together with `branch_id`, it forms the primary key.

A merge writes one row for every snapshot of the merged branch. The snapshots keep their order and get the ids that follow the latest snapshot of the receiving branch. The merge itself is committed as the snapshot after them.

For example, a branch with `branch_id` `1` was created from snapshot `5` of `main` and committed the snapshots `6` to `9`, while `main` advanced to snapshot `8`. Merging the branch moves its snapshots to `main` as the snapshots `9` to `12`, commits the merge as snapshot `13`, and writes the following rows:

| `branch_id` | `merge_snapshot_id` | `old_branch_id` | `old_snapshot_id` | `new_snapshot_id` |
| ----------: | ------------------: | --------------: | ----------------: | ----------------: |
|           0 |                  13 |               1 |                 6 |                 9 |
|           0 |                  13 |               1 |                 7 |                10 |
|           0 |                  13 |               1 |                 8 |                11 |
|           0 |                  13 |               1 |                 9 |                12 |

[Snapshot expiration]({% link docs/preview/duckdb/maintenance/expire_snapshots.md %}) of a merged snapshot removes its row from this table.
