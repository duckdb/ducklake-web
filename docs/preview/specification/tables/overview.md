---
layout: docu
title: Tables
---

DuckLake 2.0 uses 48 tables to store metadata and to stage data fragments for data inlining. Below we describe all those tables and their semantics.

The following figure shows the most important 11 tables of the DuckLake 1.0 schema. It does not show the `branch_id` columns and the visibility tables of DuckLake 2.0:

![DuckLake schema]({% link images/schema/ducklake-schema-v1.0-light.svg %}){: .lightmode-img }
![DuckLake schema]({% link images/schema/ducklake-schema-v1.0-dark.svg %}){: .darkmode-img }

## Snapshots

* [`ducklake_snapshot`]({% link docs/preview/specification/tables/ducklake_snapshot.md %})
* [`ducklake_snapshot_changes`]({% link docs/preview/specification/tables/ducklake_snapshot_changes.md %})
* [`ducklake_snapshot_tag`]({% link docs/preview/specification/tables/ducklake_snapshot_tag.md %})

## Branches

* [`ducklake_branch`]({% link docs/preview/specification/tables/ducklake_branch.md %})
* [`ducklake_snapshot_remap`]({% link docs/preview/specification/tables/ducklake_snapshot_remap.md %})

## DuckLake Schema

* [`ducklake_schema`]({% link docs/preview/specification/tables/ducklake_schema.md %})
* [`ducklake_table`]({% link docs/preview/specification/tables/ducklake_table.md %})
* [`ducklake_view`]({% link docs/preview/specification/tables/ducklake_view.md %})
* [`ducklake_column`]({% link docs/preview/specification/tables/ducklake_column.md %})

## Row Visibility

The snapshot at which a catalog row stops being valid is stored in a visibility table.

* [Row visibility tables]({% link docs/preview/specification/tables/row_visibility_tables.md %})

## Macros

* [`ducklake_macro`]({% link docs/preview/specification/tables/ducklake_macro.md %})
* [`ducklake_macro_impl`]({% link docs/preview/specification/tables/ducklake_macro_impl.md %})
* [`ducklake_macro_parameters`]({% link docs/preview/specification/tables/ducklake_macro_parameters.md %})

## Data Files and Tables

* [`ducklake_data_file`]({% link docs/preview/specification/tables/ducklake_data_file.md %})
* [`ducklake_delete_file`]({% link docs/preview/specification/tables/ducklake_delete_file.md %})
* [`ducklake_file_visibility`]({% link docs/preview/specification/tables/ducklake_file_visibility.md %})
* [`ducklake_delete_file_visibility`]({% link docs/preview/specification/tables/ducklake_delete_file_visibility.md %})
* [`ducklake_files_scheduled_for_deletion`]({% link docs/preview/specification/tables/ducklake_files_scheduled_for_deletion.md %})
* [`ducklake_inlined_data_tables`]({% link docs/preview/specification/tables/ducklake_inlined_data_tables.md %})

## Data File Mapping

* [`ducklake_column_mapping`]({% link docs/preview/specification/tables/ducklake_column_mapping.md %})
* [`ducklake_name_mapping`]({% link docs/preview/specification/tables/ducklake_name_mapping.md %})

## Statistics

DuckLake supports statistics on the table, column, and file level.

* [`ducklake_table_stats`]({% link docs/preview/specification/tables/ducklake_table_stats.md %})
* [`ducklake_table_column_stats`]({% link docs/preview/specification/tables/ducklake_table_column_stats.md %})
* [`ducklake_file_column_stats`]({% link docs/preview/specification/tables/ducklake_file_column_stats.md %})
* [`ducklake_file_variant_stats`]({% link docs/preview/specification/tables/ducklake_file_variant_stats.md %})

## Partitioning Information

DuckLake supports defining explicit partitioning.

* [`ducklake_partition_info`]({% link docs/preview/specification/tables/ducklake_partition_info.md %})
* [`ducklake_partition_column`]({% link docs/preview/specification/tables/ducklake_partition_column.md %})
* [`ducklake_file_partition_value`]({% link docs/preview/specification/tables/ducklake_file_partition_value.md %})

## Sort Information

DuckLake supports defining a sort order for tables to improve query performance.

* [`ducklake_sort_info`]({% link docs/preview/specification/tables/ducklake_sort_info.md %})
* [`ducklake_sort_expression`]({% link docs/preview/specification/tables/ducklake_sort_expression.md %})

## Auxiliary Tables

* [`ducklake_metadata`]({% link docs/preview/specification/tables/ducklake_metadata.md %})
* [`ducklake_tag`]({% link docs/preview/specification/tables/ducklake_tag.md %})
* [`ducklake_column_tag`]({% link docs/preview/specification/tables/ducklake_column_tag.md %})
* [`ducklake_view_column_tag`]({% link docs/preview/specification/tables/ducklake_view_column_tag.md %})
* [`ducklake_schema_versions`]({% link docs/preview/specification/tables/ducklake_schema_versions.md %})
* [`ducklake_id_counter`]({% link docs/preview/specification/tables/ducklake_id_counter.md %})
* [`ducklake_column_id_counter`]({% link docs/preview/specification/tables/ducklake_column_id_counter.md %})

## Full Schema Creation Script

For reference, you can see the full SQL script to create a DuckLake metadata database:

<details markdown='1'>
<summary markdown='span'>
Click here to see the SQL script for creating the schema for DuckLake's metadata.
</summary>
```sql
CREATE TABLE ducklake_branch (branch_id BIGINT PRIMARY KEY, branch_name VARCHAR, parent_id BIGINT, parent_branch_snapshot BIGINT);
CREATE TABLE ducklake_column (column_id BIGINT, begin_snapshot BIGINT, table_id BIGINT, column_order BIGINT, column_name VARCHAR, column_type VARCHAR, initial_default VARCHAR, default_value VARCHAR, nulls_allowed BOOLEAN, parent_column BIGINT, default_value_type VARCHAR, default_value_dialect VARCHAR, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_column_id_counter (table_id BIGINT, next_column_id BIGINT);
CREATE TABLE ducklake_column_mapping (mapping_id BIGINT, table_id BIGINT, "type" VARCHAR);
CREATE TABLE ducklake_column_tag (table_id BIGINT, column_id BIGINT, begin_snapshot BIGINT, "key" VARCHAR, "value" VARCHAR, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_column_tag_visibility (branch_id BIGINT, table_id BIGINT, column_id BIGINT, "key" VARCHAR, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, table_id, column_id, "key", row_branch_id, row_snapshot));
CREATE TABLE ducklake_column_visibility (branch_id BIGINT, table_id BIGINT, column_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, table_id, column_id, row_branch_id, row_snapshot));
CREATE TABLE ducklake_data_file (data_file_id BIGINT PRIMARY KEY, table_id BIGINT, file_order BIGINT, path VARCHAR, path_is_relative BOOLEAN, file_format VARCHAR, record_count BIGINT, file_size_bytes BIGINT, footer_size BIGINT, row_id_start BIGINT, partition_id BIGINT, encryption_key VARCHAR, mapping_id BIGINT, partial_max BIGINT, row_group_count BIGINT);
CREATE TABLE ducklake_delete_file (delete_file_id BIGINT PRIMARY KEY, table_id BIGINT, data_file_id BIGINT, path VARCHAR, path_is_relative BOOLEAN, format VARCHAR, delete_count BIGINT, file_size_bytes BIGINT, footer_size BIGINT, encryption_key VARCHAR, partial_max BIGINT, row_group_count BIGINT);
CREATE TABLE ducklake_delete_file_visibility (branch_id BIGINT, table_id BIGINT, delete_file_id BIGINT, snapshot_id BIGINT, is_delete BOOLEAN, PRIMARY KEY(branch_id, delete_file_id, is_delete));
CREATE TABLE ducklake_file_column_stats (data_file_id BIGINT, table_id BIGINT, column_id BIGINT, column_size_bytes BIGINT, value_count BIGINT, null_count BIGINT, min_value VARCHAR, max_value VARCHAR, contains_nan BOOLEAN, extra_stats VARCHAR, min_is_exact BOOLEAN, max_is_exact BOOLEAN);
CREATE TABLE ducklake_file_partition_value (data_file_id BIGINT, table_id BIGINT, partition_key_index BIGINT, partition_value VARCHAR);
CREATE TABLE ducklake_file_variant_stats (data_file_id BIGINT, table_id BIGINT, column_id BIGINT, variant_path VARCHAR, shredded_type VARCHAR, column_size_bytes BIGINT, value_count BIGINT, null_count BIGINT, min_value VARCHAR, max_value VARCHAR, contains_nan BOOLEAN, extra_stats VARCHAR);
CREATE TABLE ducklake_file_visibility (branch_id BIGINT, table_id BIGINT, data_file_id BIGINT, snapshot_id BIGINT, is_delete BOOLEAN, PRIMARY KEY(branch_id, data_file_id, is_delete));
CREATE TABLE ducklake_files_scheduled_for_deletion (data_file_id BIGINT, path VARCHAR, path_is_relative BOOLEAN, schedule_start TIMESTAMP WITH TIME ZONE);
CREATE TABLE ducklake_id_counter (next_catalog_id BIGINT, next_file_id BIGINT);
CREATE TABLE ducklake_inlined_data_tables (table_id BIGINT, table_name VARCHAR, schema_version BIGINT);
CREATE TABLE ducklake_inlined_data_visibility (table_id BIGINT, row_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, branch_id BIGINT, end_snapshot BIGINT, PRIMARY KEY(table_id, row_id, row_branch_id, row_snapshot, branch_id));
CREATE TABLE ducklake_macro (schema_id BIGINT, macro_id BIGINT, macro_name VARCHAR, begin_snapshot BIGINT, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_macro_impl (macro_id BIGINT, impl_id BIGINT, dialect VARCHAR, "sql" VARCHAR, "type" VARCHAR);
CREATE TABLE ducklake_macro_parameters (macro_id BIGINT, impl_id BIGINT, column_id BIGINT, parameter_name VARCHAR, parameter_type VARCHAR, default_value VARCHAR, default_value_type VARCHAR);
CREATE TABLE ducklake_macro_visibility (branch_id BIGINT, macro_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, macro_id, row_branch_id, row_snapshot));
CREATE TABLE ducklake_metadata ("key" VARCHAR NOT NULL, "value" VARCHAR NOT NULL, "scope" VARCHAR, scope_id BIGINT);
CREATE TABLE ducklake_name_mapping (mapping_id BIGINT, column_id BIGINT, source_name VARCHAR, target_field_id BIGINT, parent_column BIGINT, is_partition BOOLEAN);
CREATE TABLE ducklake_partition_column (partition_id BIGINT, table_id BIGINT, partition_key_index BIGINT, column_id BIGINT, "transform" VARCHAR);
CREATE TABLE ducklake_partition_info (partition_id BIGINT, table_id BIGINT, begin_snapshot BIGINT, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_partition_visibility (branch_id BIGINT, partition_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, partition_id, row_branch_id, row_snapshot));
CREATE TABLE ducklake_schema (schema_id BIGINT PRIMARY KEY, schema_uuid UUID, begin_snapshot BIGINT, schema_name VARCHAR, path VARCHAR, path_is_relative BOOLEAN, parent_schema_id BIGINT, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_schema_versions (begin_snapshot BIGINT, schema_version BIGINT, table_id BIGINT, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_schema_visibility (branch_id BIGINT, schema_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, schema_id, row_branch_id, row_snapshot));
CREATE TABLE ducklake_snapshot (snapshot_id BIGINT, snapshot_time TIMESTAMP WITH TIME ZONE, schema_version BIGINT, next_catalog_id BIGINT, next_file_id BIGINT, branch_id BIGINT DEFAULT 0, PRIMARY KEY(branch_id, snapshot_id));
CREATE TABLE ducklake_snapshot_changes (snapshot_id BIGINT, changes_made VARCHAR, author VARCHAR, commit_message VARCHAR, commit_extra_info VARCHAR, branch_id BIGINT DEFAULT 0, PRIMARY KEY(branch_id, snapshot_id));
CREATE TABLE ducklake_snapshot_remap (branch_id BIGINT, merge_snapshot_id BIGINT, old_branch_id BIGINT, old_snapshot_id BIGINT, new_snapshot_id BIGINT, PRIMARY KEY(branch_id, new_snapshot_id));
CREATE TABLE ducklake_snapshot_tag (tag_name VARCHAR, snapshot_id BIGINT, begin_snapshot BIGINT, expires_at TIMESTAMP WITH TIME ZONE, branch_id BIGINT DEFAULT 0, snapshot_branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_snapshot_tag_visibility (branch_id BIGINT, tag_name VARCHAR, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, tag_name, row_branch_id, row_snapshot));
CREATE TABLE ducklake_sort_expression (sort_id BIGINT, table_id BIGINT, sort_key_index BIGINT, expression VARCHAR, dialect VARCHAR, sort_direction VARCHAR, null_order VARCHAR);
CREATE TABLE ducklake_sort_info (sort_id BIGINT, table_id BIGINT, begin_snapshot BIGINT, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_sort_visibility (branch_id BIGINT, sort_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, sort_id, row_branch_id, row_snapshot));
CREATE TABLE ducklake_table (table_id BIGINT, table_uuid UUID, begin_snapshot BIGINT, schema_id BIGINT, table_name VARCHAR, path VARCHAR, path_is_relative BOOLEAN, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_table_column_stats (table_id BIGINT, column_id BIGINT, contains_null BOOLEAN, contains_nan BOOLEAN, min_value VARCHAR, max_value VARCHAR, extra_stats VARCHAR, min_is_exact BOOLEAN, max_is_exact BOOLEAN);
CREATE TABLE ducklake_table_stats (table_id BIGINT, record_count BIGINT, next_row_id BIGINT, file_size_bytes BIGINT);
CREATE TABLE ducklake_table_visibility (branch_id BIGINT, table_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, table_id, row_branch_id, row_snapshot));
CREATE TABLE ducklake_tag (object_id BIGINT, begin_snapshot BIGINT, "key" VARCHAR, "value" VARCHAR, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_tag_visibility (branch_id BIGINT, object_id BIGINT, "key" VARCHAR, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, object_id, "key", row_branch_id, row_snapshot));
CREATE TABLE ducklake_view (view_id BIGINT, view_uuid UUID, begin_snapshot BIGINT, schema_id BIGINT, view_name VARCHAR, dialect VARCHAR, "sql" VARCHAR, column_aliases VARCHAR, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_view_column_tag (view_id BIGINT, column_name VARCHAR, begin_snapshot BIGINT, "key" VARCHAR, "value" VARCHAR, branch_id BIGINT DEFAULT 0);
CREATE TABLE ducklake_view_column_tag_visibility (branch_id BIGINT, view_id BIGINT, column_name VARCHAR, "key" VARCHAR, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, view_id, column_name, "key", row_branch_id, row_snapshot));
CREATE TABLE ducklake_view_visibility (branch_id BIGINT, view_id BIGINT, row_branch_id BIGINT, row_snapshot BIGINT, end_snapshot BIGINT, PRIMARY KEY(branch_id, view_id, row_branch_id, row_snapshot));
```
</details>
