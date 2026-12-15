---
layout: docu
title: Queries
---

This page explains the queries issued to the DuckLake catalog database for reading and writing data.

## Reading Data

DuckLake specifies _tables_ and _update transactions_ to modify them. DuckLake is not a black box: all metadata is stored as SQL tables under the user's control. Of course, they can be queried in whichever way is best for a client. Below we describe a small working example to retrieve table data.

> The information below is to provide transparency to users and to aid developers making their own implementation of DuckLake.
> If you are using the `ducklake` DuckDB extension, you do not need to worry about these: the extension is running these operations in the background for you.

### Get Current Snapshot

Before anything else we need to find a snapshot id to be queried. There can be many snapshots in the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}). A snapshot id is a continuously increasing number that identifies a snapshot within its branch. In most cases, you would query the most recent one like so:

```sql
SELECT max(snapshot_id)
FROM ducklake_snapshot
WHERE branch_id = 0;
```

The queries on this page read and write the `main` branch, which has `branch_id` `0`. To read another branch, also include the rows of its ancestors as described for the [`ducklake_branch` table]({% link docs/preview/specification/tables/ducklake_branch.md %}).

### List Schemas

A DuckLake catalog can contain many SQL-style schemas, which each can contain many tables and nested schemas.
These are listed in the [`ducklake_schema` table]({% link docs/preview/specification/tables/ducklake_schema.md %}).
Here's how we get the schema rows for a given snapshot:

```sql
SELECT schema_id, schema_name, parent_schema_id
FROM ducklake_schema AS s
WHERE
    s.branch_id = 0 AND
    ⟨snapshot_id⟩ >= s.begin_snapshot AND
    NOT EXISTS (
        SELECT 1
        FROM ducklake_schema_visibility AS vis
        WHERE
            vis.schema_id = s.schema_id AND
            vis.row_branch_id = s.branch_id AND
            vis.row_snapshot = s.begin_snapshot AND
            vis.branch_id = 0 AND
            ⟨snapshot_id⟩ >= vis.end_snapshot
    );
```

where

- `⟨snapshot_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `snapshot_id` column in the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}).

A row is visible from its `begin_snapshot` until the `end_snapshot` stored in its [row visibility table]({% link docs/preview/specification/tables/row_visibility_tables.md %}). A row without an entry there for `branch_id` `0` is still valid on `main`.

`parent_schema_id` identifies a nested schema's parent.
We follow the parent chain to construct its full name.
Each parent must also be visible at the requested snapshot.

### List Tables

We can list the tables available in a schema for a specific snapshot using the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}):

```sql
SELECT table_id, table_name
FROM ducklake_table AS t
WHERE
    t.schema_id = ⟨schema_id⟩ AND
    t.branch_id = 0 AND
    ⟨snapshot_id⟩ >= t.begin_snapshot AND
    NOT EXISTS (
        SELECT 1
        FROM ducklake_table_visibility AS vis
        WHERE
            vis.table_id = t.table_id AND
            vis.row_branch_id = t.branch_id AND
            vis.row_snapshot = t.begin_snapshot AND
            vis.branch_id = 0 AND
            ⟨snapshot_id⟩ >= vis.end_snapshot
    );
```

where

- `⟨schema_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `schema_id` column in the [`ducklake_schema` table]({% link docs/preview/specification/tables/ducklake_schema.md %}).
- `⟨snapshot_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `snapshot_id` column in the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}).

### Show the Structure of a Table

For each given table, we can list the available top-level columns using the [`ducklake_column` table]({% link docs/preview/specification/tables/ducklake_column.md %}):

```sql
SELECT column_id, column_name, column_type
FROM ducklake_column AS c
WHERE
    c.table_id = ⟨table_id⟩ AND
    c.parent_column IS NULL AND
    c.branch_id = 0 AND
    ⟨snapshot_id⟩ >= c.begin_snapshot AND
    NOT EXISTS (
        SELECT 1
        FROM ducklake_column_visibility AS vis
        WHERE
            vis.table_id = c.table_id AND
            vis.column_id = c.column_id AND
            vis.row_branch_id = c.branch_id AND
            vis.row_snapshot = c.begin_snapshot AND
            vis.branch_id = 0 AND
            ⟨snapshot_id⟩ >= vis.end_snapshot
    )
ORDER BY column_order;
```

where

- `⟨table_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `table_id` column in the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `⟨snapshot_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `snapshot_id` column in the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}).

> DuckLake supports nested columns – the filter for `parent_column IS NULL` only shows the top-level columns.

For the list of supported data types, please refer to the [“Data Types” page]({% link docs/preview/specification/data_types.md %}).

### `SELECT`

Now that we know the table structure we can query actual data from the Parquet files that store table data. We need to join the list of data files with the list of delete files (if any). On `main`, there can be at most one delete file per data file in a single snapshot.

```sql
SELECT data.path AS data_file_path, del.path AS delete_file_path,
    data.data_file_id,
    data.path_is_relative AS data_path_is_relative,
    data.row_group_count,
    data.partial_max AS data_partial_max,
    del.path_is_relative AS delete_path_is_relative,
    del.format AS delete_file_format,
    del.partial_max AS delete_partial_max
FROM ducklake_data_file AS data
JOIN ducklake_file_visibility AS added
    ON added.data_file_id = data.data_file_id
    AND added.branch_id = 0
    AND NOT added.is_delete
LEFT JOIN ducklake_file_visibility AS ended
    ON ended.data_file_id = data.data_file_id
    AND ended.branch_id = 0
    AND ended.is_delete
LEFT JOIN (
    SELECT del_file.*
    FROM ducklake_delete_file AS del_file
    JOIN ducklake_delete_file_visibility AS del_added
        ON del_added.delete_file_id = del_file.delete_file_id
        AND del_added.branch_id = 0
        AND NOT del_added.is_delete
    LEFT JOIN ducklake_delete_file_visibility AS del_ended
        ON del_ended.delete_file_id = del_file.delete_file_id
        AND del_ended.branch_id = 0
        AND del_ended.is_delete
    WHERE
        ⟨snapshot_id⟩ >= del_added.snapshot_id AND
        (⟨snapshot_id⟩ < del_ended.snapshot_id OR del_ended.snapshot_id IS NULL)
    ) AS del
    ON del.data_file_id = data.data_file_id
WHERE
    data.table_id = ⟨table_id⟩ AND
    ⟨snapshot_id⟩ >= added.snapshot_id AND
    (⟨snapshot_id⟩ < ended.snapshot_id OR ended.snapshot_id IS NULL)
ORDER BY file_order;
```

where

- `⟨table_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `table_id` column in the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `⟨snapshot_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `snapshot_id` column in the [`ducklake_snapshot` table]({% link docs/preview/specification/tables/ducklake_snapshot.md %}).

A file is part of the table from its add event until its delete event in the [`ducklake_file_visibility` table]({% link docs/preview/specification/tables/ducklake_file_visibility.md %}). The [`ducklake_delete_file_visibility` table]({% link docs/preview/specification/tables/ducklake_delete_file_visibility.md %}) stores the same events for delete files.

Now we have a list of files. In order to reconstruct actual table rows, we need to read the rows from the `data_file_path` files and remove the rows labeled as deleted in the `delete_file_path`.
If `data_partial_max` exceeds the requested snapshot, we filter rows by their `_ducklake_internal_snapshot_id`.
For a Parquet delete file that contains the `_ducklake_internal_snapshot_id` column, we apply only the deletions whose `_ducklake_internal_snapshot_id` does not exceed the requested snapshot.
`delete_partial_max` can be `NULL` for such a file.
For a Puffin file, we select the deletion vector as described for the [delete file's format]({% link docs/preview/specification/tables/ducklake_delete_file.md %}).

Not all files have to contain all the columns currently defined in the table, some files may also have columns that existed previously but have been removed.

> DuckLake also supports changing the schema, see [schema evolution]({% link docs/preview/duckdb/usage/schema_evolution.md %}).

#### Note on Paths

In DuckLake, schema paths can be relative to the initially specified data path, table paths to the schema path, and data and delete file paths to the table path.
The `path_is_relative` field in each entry determines whether to apply that prefix.
A nested schema's relative path is relative to the catalog's `data_path` from [`ducklake_metadata`]({% link docs/preview/specification/tables/ducklake_metadata.md %}), not its parent's path.

### Read Inlined Data

We can find a table's inlined data through the [`ducklake_inlined_data_tables` table]({% link docs/preview/specification/tables/ducklake_inlined_data_tables.md %}):

```sql
SELECT table_name, schema_version
FROM ducklake_inlined_data_tables
WHERE table_id = ⟨table_id⟩;
```

To read visible rows from one of these tables:

```sql
SELECT _ducklake_row_id, ⟨column_list⟩
FROM ⟨inlined_table_name⟩ AS inlined
WHERE
    inlined._ducklake_branch_id = 0 AND
    ⟨snapshot_id⟩ >= inlined._ducklake_begin_snapshot AND
    NOT EXISTS (
        SELECT 1
        FROM ducklake_inlined_data_visibility AS vis
        WHERE
            vis.table_id = ⟨table_id⟩ AND
            vis.row_id = inlined._ducklake_row_id AND
            vis.row_branch_id = inlined._ducklake_branch_id AND
            vis.row_snapshot = inlined._ducklake_begin_snapshot AND
            vis.branch_id = 0 AND
            ⟨snapshot_id⟩ >= vis.end_snapshot
    );
```

We use the registered `schema_version` to interpret the stored columns and their [type encodings]({% link docs/preview/specification/data_types.md %}#type-encoding-for-data-inlining).

If `ducklake_inlined_delete_⟨table_id⟩`{:.language-sql .highlight} exists, we also read its deletions:

```sql
SELECT file_id, row_id
FROM ducklake_inlined_delete_⟨table_id⟩
WHERE
    branch_id = 0 AND
    ⟨snapshot_id⟩ >= begin_snapshot;
```

Here `row_id` is a position within the Parquet file identified by `file_id`.

### `SELECT` with File Pruning

One of the main strengths of lakehouse formats is the ability to *prune* files that cannot contain data relevant to the query.
The [`ducklake_file_column_stats` table]({% link docs/preview/specification/tables/ducklake_file_column_stats.md %}) contains the file-level statistics.
We can use the information there to prune the list of files to be read if a filter predicate is given.

We can get a list of all files that are part of a given table like described above. We can then reduce that list to only relevant files by querying the per-file column statistics. For example, for equality with a scalar other than `NaN` whose bounds can be cast to a SQL type, we can find the relevant files using the query below:

```sql
SELECT data.data_file_id
FROM ducklake_data_file AS data
JOIN ducklake_file_visibility AS added
    ON added.data_file_id = data.data_file_id
    AND added.branch_id = 0
    AND NOT added.is_delete
LEFT JOIN ducklake_file_visibility AS ended
    ON ended.data_file_id = data.data_file_id
    AND ended.branch_id = 0
    AND ended.is_delete
LEFT JOIN ducklake_file_column_stats AS stats
    ON data.data_file_id = stats.data_file_id
    AND data.table_id = stats.table_id
    AND stats.column_id = ⟨column_id⟩
WHERE
    data.table_id = ⟨table_id⟩ AND
    ⟨snapshot_id⟩ >= added.snapshot_id AND
    (⟨snapshot_id⟩ < ended.snapshot_id OR ended.snapshot_id IS NULL) AND
    (⟨scalar⟩ >= CAST(stats.min_value AS ⟨sql_type⟩) OR stats.min_value IS NULL) AND
    (⟨scalar⟩ <= CAST(stats.max_value AS ⟨sql_type⟩) OR stats.max_value IS NULL);
```

where

- `⟨table_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `table_id` column in the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `⟨column_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `column_id` column in the [`ducklake_column` table]({% link docs/preview/specification/tables/ducklake_column.md %}).
- `⟨scalar⟩`{:.language-sql .highlight} is the scalar comparison value for the pruning.
- `⟨snapshot_id⟩`{:.language-sql .highlight} is the requested snapshot.
- `⟨sql_type⟩`{:.language-sql .highlight} is the SQL type of the column, e.g., `INTEGER` for `int32`.

Of course, other filter predicates like “greater than” will require slightly different filtering here.
Both exact and conservative bounds can be used for file pruning.
Missing bounds cannot exclude a file.

> The minimum and maximum values for each column are stored as strings and need to be cast for correct range filters on numeric columns.

## Writing Data

### Snapshot Creation

Any changes to data stored in DuckLake require the creation of a new snapshot. We need to:

- create a new snapshot in [`ducklake_snapshot`]({% link docs/preview/specification/tables/ducklake_snapshot.md %}),
- log the changes a snapshot made in [`ducklake_snapshot_changes`]({% link docs/preview/specification/tables/ducklake_snapshot_changes.md %}), and
- store the next unused ids in [`ducklake_id_counter`]({% link docs/preview/specification/tables/ducklake_id_counter.md %})

```sql
INSERT INTO ducklake_snapshot (
    snapshot_id,
    snapshot_time,
    schema_version,
    next_catalog_id,
    next_file_id,
    branch_id
)
VALUES (
    ⟨snapshot_id⟩,
    now(),
    ⟨schema_version⟩,
    ⟨next_catalog_id⟩,
    ⟨next_file_id⟩,
    0
);

INSERT INTO ducklake_snapshot_changes (
    snapshot_id,
    changes_made,
    author,
    commit_message,
    commit_extra_info,
    branch_id
)
VALUES (
    ⟨snapshot_id⟩,
    ⟨changes⟩,
    ⟨author⟩,
    ⟨commit_message⟩,
    ⟨commit_extra_info⟩,
    0
);

UPDATE ducklake_id_counter
SET
    next_catalog_id = ⟨next_catalog_id⟩,
    next_file_id = ⟨next_file_id⟩;
```

where

- `⟨snapshot_id⟩`{:.language-sql .highlight} is the new snapshot identifier. This should be `max(snapshot_id) + 1` of the branch.
- `⟨schema_version⟩`{:.language-sql .highlight} is the schema version for the new snapshot. If any schema changes are made, this needs to be incremented. Otherwise the previous snapshot's `schema_version` can be re-used.
- `⟨next_catalog_id⟩`{:.language-sql .highlight} gives the next unused identifier for tables, schemas, views, macros, partitioning specifications, or sort configurations. Read it from the `ducklake_id_counter` table. This only has to be incremented if new catalog entries are created.
- `⟨next_file_id⟩`{:.language-sql .highlight} is the same but for data files, delete files, and column mappings.
- `⟨changes⟩`{:.language-sql .highlight} contains a list of changes performed by the snapshot. See the list of possible values in the [`ducklake_snapshot_changes` table's documentation]({% link docs/preview/specification/tables/ducklake_snapshot_changes.md %}).
- `⟨author⟩`{:.language-sql .highlight} contains information about the author of the commit (optional).
- `⟨commit_message⟩`{:.language-sql .highlight} attaches a commit message to the transaction (optional).
- `⟨commit_extra_info⟩`{:.language-sql .highlight} attaches extra information to the transaction (optional).

### `CREATE SCHEMA`

A schema is a collection of tables, views, macros, and nested schemas. In order to create a new schema, we can just insert into the [`ducklake_schema` table]({% link docs/preview/specification/tables/ducklake_schema.md %}):

```sql
INSERT INTO ducklake_schema (
    schema_id,
    schema_uuid,
    begin_snapshot,
    schema_name,
    path,
    path_is_relative,
    parent_schema_id,
    branch_id
)
VALUES (
    ⟨schema_id⟩,
    uuid(),
    ⟨snapshot_id⟩,
    ⟨schema_name⟩,
    ⟨schema_path⟩,
    true,
    ⟨parent_schema_id⟩,
    0
);
```

where

- `⟨schema_id⟩`{:.language-sql .highlight} is the new schema identifier. Use `next_catalog_id` from the `ducklake_id_counter` table, then increment it.
- `⟨snapshot_id⟩`{:.language-sql .highlight} is the snapshot identifier of the new snapshot as described above.
- `⟨schema_name⟩`{:.language-sql .highlight} is the name of the new schema.
- `⟨schema_path⟩`{:.language-sql .highlight} is the schema's path relative to the catalog's `data_path`, ending with `/`, e.g., `my_schema/`.
- `⟨parent_schema_id⟩`{:.language-sql .highlight} is the parent schema's id, or `NULL` for a top-level schema.

### `CREATE TABLE`

Creating a table in a schema is very similar to creating a schema. We insert into the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}):

```sql
INSERT INTO ducklake_table (
    table_id,
    table_uuid,
    begin_snapshot,
    schema_id,
    table_name,
    path,
    path_is_relative,
    branch_id
)
VALUES (
    ⟨table_id⟩,
    uuid(),
    ⟨snapshot_id⟩,
    ⟨schema_id⟩,
    ⟨table_name⟩,
    ⟨table_path⟩,
    true,
    0
);
```

where

- `⟨table_id⟩`{:.language-sql .highlight} is the new table identifier. Use the next unused `next_catalog_id`, then increment it.
- `⟨snapshot_id⟩`{:.language-sql .highlight} is the snapshot identifier of the new snapshot as described above.
- `⟨schema_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `schema_id` column in the [`ducklake_schema` table]({% link docs/preview/specification/tables/ducklake_schema.md %}) table.
- `⟨table_name⟩`{:.language-sql .highlight} is the name of the new table.
- `⟨table_path⟩`{:.language-sql .highlight} is the table's path relative to its schema's path, ending with `/`, e.g., `my_table/`.

A table needs some columns, we can add columns to the new table by inserting into the [`ducklake_column` table]({% link docs/preview/specification/tables/ducklake_column.md %}) table.
For each column to be added, we run the following query:

```sql
INSERT INTO ducklake_column (
    column_id,
    begin_snapshot,
    table_id,
    column_order,
    column_name,
    column_type,
    nulls_allowed,
    branch_id
)
VALUES (
    ⟨column_id⟩,
    ⟨snapshot_id⟩,
    ⟨table_id⟩,
    ⟨column_order⟩,
    ⟨column_name⟩,
    ⟨column_type⟩,
    ⟨nulls_allowed⟩,
    0
);
```

where

- `⟨column_id⟩`{:.language-sql .highlight} is the new column identifier. This ID must be unique *within the table* over its entire life time.
- `⟨snapshot_id⟩`{:.language-sql .highlight} is the snapshot identifier of the new snapshot as described above.
- `⟨table_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `table_id` column in the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `⟨column_order⟩`{:.language-sql .highlight} is a number that defines where the column is placed in an ordered list of columns.
- `⟨column_name⟩`{:.language-sql .highlight} is the name of the column.
- `⟨column_type⟩`{:.language-sql .highlight} is the data type of the column. See the [“Data Types” page]({% link docs/preview/specification/data_types.md %}) for details.
- `⟨nulls_allowed⟩`{:.language-sql .highlight} is a boolean that defines if `NULL` values can be stored in the column. Typically set to `true`.

> We skipped some complexity in this example around default values and nested types and just left those fields as `NULL`.
> See the table schema definition for additional details.

We also store the next unused column identifier of the table in the [`ducklake_column_id_counter` table]({% link docs/preview/specification/tables/ducklake_column_id_counter.md %}):

```sql
INSERT INTO ducklake_column_id_counter (table_id, next_column_id)
VALUES (⟨table_id⟩, ⟨next_column_id⟩);
```

where

- `⟨table_id⟩`{:.language-sql .highlight} is the identifier of the new table.
- `⟨next_column_id⟩`{:.language-sql .highlight} is one above the highest `column_id` of the new table.

Finally, we record the schema version with which the table starts in the [`ducklake_schema_versions` table]({% link docs/preview/specification/tables/ducklake_schema_versions.md %}):

```sql
INSERT INTO ducklake_schema_versions (begin_snapshot, schema_version, table_id, branch_id)
VALUES (⟨snapshot_id⟩, ⟨schema_version⟩, ⟨table_id⟩, 0);
```

where

- `⟨schema_version⟩`{:.language-sql .highlight} is the `schema_version` of the new snapshot.

### `DROP TABLE`

Dropping a table in DuckLake requires ending all versioned metadata entries corresponding to the dropped table ID.
For the rows of the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}), we insert the end into their [row visibility table]({% link docs/preview/specification/tables/row_visibility_tables.md %}):

```sql
INSERT INTO ducklake_table_visibility (
    branch_id,
    table_id,
    row_branch_id,
    row_snapshot,
    end_snapshot
)
SELECT 0, t.table_id, t.branch_id, t.begin_snapshot, ⟨snapshot_id⟩
FROM ducklake_table AS t
WHERE
    t.table_id = ⟨table_id⟩ AND
    t.branch_id = 0 AND
    NOT EXISTS (
        SELECT 1
        FROM ducklake_table_visibility AS vis
        WHERE
            vis.table_id = t.table_id AND
            vis.row_branch_id = t.branch_id AND
            vis.row_snapshot = t.begin_snapshot AND
            vis.branch_id = 0
    );
```

We run the same statement for the rows of the table in `ducklake_column`, `ducklake_partition_info`, `ducklake_sort_info`, `ducklake_column_tag`, and `ducklake_tag`, using their visibility tables and key columns. In `ducklake_tag`, the table is identified by `object_id`.

For the data files of the table, we insert a delete event into the [`ducklake_file_visibility` table]({% link docs/preview/specification/tables/ducklake_file_visibility.md %}):

```sql
INSERT INTO ducklake_file_visibility (
    branch_id,
    table_id,
    data_file_id,
    snapshot_id,
    is_delete
)
SELECT 0, added.table_id, added.data_file_id, ⟨snapshot_id⟩, true
FROM ducklake_file_visibility AS added
WHERE
    added.table_id = ⟨table_id⟩ AND
    added.branch_id = 0 AND
    NOT added.is_delete AND
    NOT EXISTS (
        SELECT 1
        FROM ducklake_file_visibility AS ended
        WHERE
            ended.data_file_id = added.data_file_id AND
            ended.branch_id = 0 AND
            ended.is_delete
    );
```

We run the same statement for the delete files of the table, using the [`ducklake_delete_file_visibility` table]({% link docs/preview/specification/tables/ducklake_delete_file_visibility.md %}) and `delete_file_id`.

where

- `⟨snapshot_id⟩`{:.language-sql .highlight} is the snapshot identifier of the new snapshot as described above.
- `⟨table_id⟩`{:.language-sql .highlight} is the identifier of the table that will be dropped.

### `DROP SCHEMA`

Dropping a schema in DuckLake requires inserting its end into the `ducklake_schema_visibility` table.

```sql
INSERT INTO ducklake_schema_visibility (
    branch_id,
    schema_id,
    row_branch_id,
    row_snapshot,
    end_snapshot
)
SELECT 0, schema_id, branch_id, begin_snapshot, ⟨snapshot_id⟩
FROM ducklake_schema
WHERE
    schema_id = ⟨schema_id⟩ AND
    branch_id = 0;
```

where

- `⟨snapshot_id⟩`{:.language-sql .highlight} is the snapshot identifier of the new snapshot as described above.
- `⟨schema_id⟩`{:.language-sql .highlight} is the identifier of the schema that will be dropped.

> `DROP SCHEMA` without `CASCADE` is only allowed on empty schemas. Ensure that all tables, views, macros, and nested schemas within the schema are dropped beforehand.

### `INSERT`

Inserting data into a DuckLake table consists of two main steps:
first, we need to write a Parquet file containing the actual row data to storage, and
second, we need to register that file in the metadata tables and update global statistics.
Let's assume the file has already been written.

```sql
INSERT INTO ducklake_data_file (
    data_file_id,
    table_id,
    path,
    path_is_relative,
    file_format,
    record_count,
    file_size_bytes,
    footer_size,
    row_id_start,
    row_group_count
)
VALUES (
    ⟨data_file_id⟩,
    ⟨table_id⟩,
    ⟨path⟩,
    true,
    'parquet',
    ⟨record_count⟩,
    ⟨file_size_bytes⟩,
    ⟨footer_size⟩,
    ⟨row_id_start⟩,
    ⟨row_group_count⟩
);

INSERT INTO ducklake_file_visibility (
    branch_id,
    table_id,
    data_file_id,
    snapshot_id,
    is_delete
)
VALUES (
    0,
    ⟨table_id⟩,
    ⟨data_file_id⟩,
    ⟨snapshot_id⟩,
    false
);
```

where

- `⟨data_file_id⟩`{:.language-sql .highlight} is the new data file identifier. Use `next_file_id` from the `ducklake_id_counter` table, then increment it.
- `⟨table_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `table_id` column in the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `⟨snapshot_id⟩`{:.language-sql .highlight} is the snapshot identifier of the new snapshot as described above.
- `⟨path⟩`{:.language-sql .highlight} is the file name relative to the table's data path.
- `⟨record_count⟩`{:.language-sql .highlight} is the number of rows in the file.
- `⟨file_size_bytes⟩`{:.language-sql .highlight} is the file size.
- `⟨footer_size⟩`{:.language-sql .highlight} is the size in bytes of the Parquet footer. This helps with efficiently reading the file.
- `⟨row_id_start⟩`{:.language-sql .highlight} is the first logical row ID from the file. This number can be read from the [`ducklake_table_stats` table]({% link docs/preview/specification/tables/ducklake_table_stats.md %}) via column `next_row_id`.
- `⟨row_group_count⟩`{:.language-sql .highlight} is the number of Parquet row groups, or `NULL` if unknown.

We have omitted some complexity around relative paths, encrypted files, partitioning, and partial files in this example.
Refer to the [`ducklake_data_file` table]({% link docs/preview/specification/tables/ducklake_data_file.md %}) documentation for details.

> DuckLake also supports changing the schema, see [schema evolution]({% link docs/preview/duckdb/usage/schema_evolution.md %}).

We also have to update some statistics in the [`ducklake_table_stats` table]({% link docs/preview/specification/tables/ducklake_table_stats.md %}) and [`ducklake_table_column_stats` table]({% link docs/preview/specification/tables/ducklake_table_column_stats.md %}) tables.
This example uses a scalar column whose bounds can be cast to a SQL type.

```sql
UPDATE ducklake_table_stats
SET
    record_count = record_count + ⟨record_count⟩,
    next_row_id = next_row_id + ⟨record_count⟩,
    file_size_bytes = file_size_bytes + ⟨file_size_bytes⟩
WHERE table_id = ⟨table_id⟩;

UPDATE ducklake_table_column_stats
SET
    contains_null = contains_null OR ⟨null_count⟩ > 0,
    contains_nan = contains_nan OR ⟨contains_nan⟩,
    min_value = CASE
        WHEN min_value IS NULL OR ⟨min_value⟩ IS NULL THEN NULL
        ELSE CAST(least(CAST(min_value AS ⟨sql_type⟩), CAST(⟨min_value⟩ AS ⟨sql_type⟩)) AS VARCHAR)
    END,
    max_value = CASE
        WHEN max_value IS NULL OR ⟨max_value⟩ IS NULL THEN NULL
        ELSE CAST(greatest(CAST(max_value AS ⟨sql_type⟩), CAST(⟨max_value⟩ AS ⟨sql_type⟩)) AS VARCHAR)
    END,
    min_is_exact = min_is_exact AND ⟨min_is_exact⟩,
    max_is_exact = max_is_exact AND ⟨max_is_exact⟩
WHERE
    table_id = ⟨table_id⟩ AND
    column_id = ⟨column_id⟩;

INSERT INTO ducklake_file_column_stats (
    data_file_id,
    table_id,
    column_id,
    value_count,
    null_count,
    min_value,
    max_value,
    contains_nan,
    min_is_exact,
    max_is_exact
)
VALUES (
    ⟨data_file_id⟩,
    ⟨table_id⟩,
    ⟨column_id⟩,
    ⟨value_count⟩,
    ⟨null_count⟩,
    ⟨min_value⟩,
    ⟨max_value⟩,
    ⟨contains_nan⟩,
    ⟨min_is_exact⟩,
    ⟨max_is_exact⟩
);
```

where

- `⟨table_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `table_id` column in the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `⟨column_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `column_id` column in the [`ducklake_column` table]({% link docs/preview/specification/tables/ducklake_column.md %}).
- `⟨data_file_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `data_file_id` column in the [`ducklake_data_file` table]({% link docs/preview/specification/tables/ducklake_data_file.md %}).
- `⟨record_count⟩`{:.language-sql .highlight} is the number of rows in the new data file.
- `⟨value_count⟩`{:.language-sql .highlight} is the number of non-`NULL` values (including `NaN` values) in the file column.
- `⟨null_count⟩`{:.language-sql .highlight} is the number of `NULL` values in the file column.
- `⟨min_value⟩`{:.language-sql .highlight} is a *lower bound* for the file column as a string.
- `⟨max_value⟩`{:.language-sql .highlight} is an *upper bound* for the file column as a string.
- `⟨file_size_bytes⟩`{:.language-sql .highlight} is the size of the new Parquet file.
- `⟨contains_nan⟩`{:.language-sql .highlight} is a flag whether the column contains any `NaN` values. This is only relevant for floating-point types.
- `⟨sql_type⟩`{:.language-sql .highlight} is the SQL type used to compare the bounds.
- `⟨min_is_exact⟩`{:.language-sql .highlight} and `⟨max_is_exact⟩`{:.language-sql .highlight} indicate whether the new bounds are exact. Use `NULL` when a bound or its exactness is unknown.

> This example assumes there are already rows in the table statistics tables. If there are none, we need to use `INSERT` instead of `UPDATE` here.
> We also skipped the `column_size_bytes` column here, it can safely be set to `NULL`.

### `DELETE`

Deleting data from a DuckLake table using a Parquet delete file consists of two main steps:
first, we need to write a _Parquet delete file_ containing the row index to be deleted to storage, and
second, we need to register that delete file in the metadata tables.
Let's assume the file has already been written.
This example creates the first delete file for a data file.

```sql
INSERT INTO ducklake_delete_file (
    delete_file_id,
    table_id,
    data_file_id,
    path,
    path_is_relative,
    format,
    delete_count,
    file_size_bytes,
    footer_size,
    row_group_count
)
VALUES (
    ⟨delete_file_id⟩,
    ⟨table_id⟩,
    ⟨data_file_id⟩,
    ⟨path⟩,
    true,
    'parquet',
    ⟨delete_count⟩,
    ⟨file_size_bytes⟩,
    ⟨footer_size⟩,
    ⟨row_group_count⟩
);

INSERT INTO ducklake_delete_file_visibility (
    branch_id,
    table_id,
    delete_file_id,
    snapshot_id,
    is_delete
)
VALUES (
    0,
    ⟨table_id⟩,
    ⟨delete_file_id⟩,
    ⟨snapshot_id⟩,
    false
);
```

where

- `⟨delete_file_id⟩`{:.language-sql .highlight} is the identifier for the new delete file. Use `next_file_id` from the `ducklake_id_counter` table, then increment it.
- `⟨table_id⟩`{:.language-sql .highlight} is a `BIGINT` referring to the `table_id` column in the [`ducklake_table` table]({% link docs/preview/specification/tables/ducklake_table.md %}).
- `⟨snapshot_id⟩`{:.language-sql .highlight} is the snapshot identifier of the new snapshot as described above.
- `⟨data_file_id⟩`{:.language-sql .highlight} is the identifier of the data file from which the rows are to be deleted.
- `⟨path⟩`{:.language-sql .highlight} is the file name relative to the table's data path.
- `⟨delete_count⟩`{:.language-sql .highlight} is the number of deletion records in the file.
- `⟨file_size_bytes⟩`{:.language-sql .highlight} is the file size.
- `⟨footer_size⟩`{:.language-sql .highlight} is the size in bytes of the Parquet footer. This helps with efficiently reading the file.
- `⟨row_group_count⟩`{:.language-sql .highlight} is the number of Parquet row groups, or `NULL` if unknown.

Notes:

- We have omitted some complexity around relative paths and encrypted files in this example. Refer to the [`ducklake_delete_file` table]({% link docs/preview/specification/tables/ducklake_delete_file.md %}) documentation for details.

- In DuckLake, the strategy used for `DELETE` operations is **merge-on-read**. Delete files are referenced in the [`ducklake_delete_file` table]({% link docs/preview/specification/tables/ducklake_delete_file.md %}).

- A `DELETE` that writes a delete file does not update the [`ducklake_table_stats` table]({% link docs/preview/specification/tables/ducklake_table_stats.md %}) or the column statistics. `record_count` keeps counting the rows of the live data files, including rows marked as deleted, and DuckDB compares it with the live row count to decide whether the column bounds are exact. The column bounds stay valid because deletions do not violate them.

- A `DELETE` that removes all remaining rows of a data file writes no delete file. It inserts a delete event for the data file into the [`ducklake_file_visibility` table]({% link docs/preview/specification/tables/ducklake_file_visibility.md %}), subtracts the file from `record_count` and `file_size_bytes`, and can recompute the column statistics as described for the [`ducklake_table_column_stats` table]({% link docs/preview/specification/tables/ducklake_table_column_stats.md %}). Such a commit advances `next_file_id`.

### `UPDATE`

In DuckLake, `UPDATE` operations are expressed as a combination of a `DELETE` followed by an `INSERT`. Specifically, the outdated row is marked for deletion, and the updated version of that row is inserted. As a result, the changes to the metadata tables are equivalent to performing a `DELETE` and an `INSERT` operation sequentially within the same transaction.
