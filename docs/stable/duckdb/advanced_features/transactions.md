---
layout: docu
title: Transactions
---

DuckLake has full support for [ACID](https://en.wikipedia.org/wiki/ACID) and offers snapshot isolation for data and catalog changes.
Data changes and DDL statements such as `CREATE TABLE` or `ALTER TABLE` have full transactional support.
Transactions have all-or-nothing semantics and can be composed of multiple changes that are made to the database.

The extension uses the transaction syntax described in the [DuckDB documentation](https://duckdb.org/docs/current/sql/statements/transactions).
`ROLLBACK` and its alias `ABORT` revert the current transaction.

```sql
ATTACH 'ducklake:my_ducklake.ducklake' AS my_ducklake;
USE my_ducklake;

BEGIN TRANSACTION;
CREATE TABLE tbl (i INTEGER);
INSERT INTO tbl VALUES (1);
COMMIT;

BEGIN TRANSACTION;
INSERT INTO tbl VALUES (2);
ROLLBACK;

SELECT * FROM tbl;
```

The first transaction commits the creation of `tbl` and the first row.
The second transaction rolls back the insert, so the query returns only `1`.

In the context of DuckLake, one committed transaction containing data or DDL changes (i.e., a `BEGIN-COMMIT` block) represents one [snapshot]({% link docs/stable/duckdb/usage/snapshots.md %}).
Read-only transactions, and transactions that only insert rows and delete all of those rows before committing, do not create a snapshot.

Explicit [time travel]({% link docs/stable/duckdb/usage/time_travel.md %}) queries read committed data at the requested snapshot and exclude the transaction's own uncommitted writes.
A transaction cannot time travel to snapshots committed after it started.

If multiple transactions are being performed concurrently in one table, the `ducklake` extension has some default configurations for a retry mechanism. This default configurations can be [overridden]({% link docs/stable/duckdb/usage/configuration.md %}).
