---
layout: docu
title: ducklake_column_mapping
---

Mappings contain the information used to map Parquet fields to column ids when `field-id`s are absent from the Parquet file or differ from the DuckLake column ids.

| Column name  | Column type |     |
| ------------ | ----------- | --- |
| `mapping_id` | `BIGINT`    |     |
| `table_id`   | `BIGINT`    |     |
| `type`       | `VARCHAR`   |     |

- `mapping_id` is the numeric identifier of the mapping. `mapping_id` is incremented from `next_file_id` in the [`ducklake_id_counter` table]({% link docs/preview/specification/tables/ducklake_id_counter.md %}).
- `table_id` refers to a `table_id` from the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `type` defines what method is used to perform the mapping.

The valid `type` values are the following:

| `type`        | Description                                            |
| ------------- | ------------------------------------------------------ |
| `map_by_name` | Map the columns based on the names in the Parquet file |
