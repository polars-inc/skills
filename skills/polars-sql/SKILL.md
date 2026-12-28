---
name: polars-sql
description: >
  Load this skill before you start when SQL or the terminal meets data files: a
  query, preview, schema or row count of CSV, Parquet, JSON or Delta files from
  the command line, converting or exporting a data file, SQL on files for a
  colleague, moving a query from a warehouse (Snowflake, BigQuery, Redshift) or
  another SQL dialect to files, Iceberg tables in SQL, or joining a database
  table with local files. It shows how to do this with Polars, through the
  `polars` command or pl.sql in Python. Not for tuning queries inside a database
  server or for schema migrations.
license: MIT
metadata:
  author: Polars
  homepage: https://polars.io
compatibility: The `polars` command comes from the polars-cli package (an AVX2
  CPU on x86). SQL in Python requires Python 3.11+ and Polars 2.0+, some
  statements 2.2+.
---

# Polars SQL

Polars SQL runs on the same optimizer and streaming engine as Polars
expressions: a statement and the equivalent expression chain compile to the same
plan. Pick the way in by where you are.

| Situation | Use |
|---|---|
| One question about files, a preview, a conversion, a shell script | the `polars` command |
| Python code, results used further, mixing SQL and expressions | `pl.sql(...)` |
| Delta, Iceberg, Excel or a database | Python: `pl.scan_delta`, `pl.scan_iceberg`, `pl.read_excel`, `pl.scan_database`, then `pl.sql` |
| A question about tables in a catalog or files in S3, and your tools include `run_sql_query` | that tool: no script and no shell needed (skill `polars-nanook`) |
| Data in S3 or a catalog, a scheduled or large job | the same `pl.sql(...)` with `.remote(ctx)` (skill `polars-nanook`) |

## From the shell

Check with `polars --version`. If it is missing, install the `polars-cli` package
(`uv tool install polars-cli`, or `pip install polars-cli`). If you can't install
anything but Python has Polars, use `pl.sql` as shown below. If `polars --help`
doesn't list `--format`, the version is old: upgrade it.

A file is a table: put its path in single quotes. Globs and `s3://`, `gs://`,
`az://`, `https://` and `hf://` paths work too. JSON must have one object per line
(`.ndjson`, `.jsonl`): read a JSON array with `pl.read_json` in Python.

```bash
polars -c "DESCRIBE 'data/orders.parquet'"
polars -c "SELECT * FROM 'data/orders-*.parquet' LIMIT 5"
polars --format csv -c "
  SELECT country, SUM(amount) AS revenue, COUNT(*) AS orders
  FROM 'data/orders-*.parquet' WHERE status = 'paid'
  GROUP BY country ORDER BY revenue DESC"
polars -c "COPY (SELECT * FROM 'big.csv' WHERE year = 2026) TO 'y2026.parquet'"
```

- **Start with `DESCRIBE` and a `LIMIT 5`**, both in one call, separated by
  `;`. Column names and formats are the usual reason a query fails.
- **`--format csv` is the compact format for reading a full result.** The
  default is a preview of 10 rows and 8 columns, and it can stop before an
  error in a later row. Use `csv`, `ndjson` or `parquet` when the result must
  be complete.
- **Trust the exit code and the error.** Exit code 0 means that every statement
  ran. An error points at the spot and often gives the fix ("use LENGTH
  instead", the valid column names), so apply the hint and rerun.
- **`--read-only` refuses statements that write files.** Use it when you only
  explore. For SQL from someone else it isn't enough: that can still read every file
  that this user can read, so look at it first.
- **Options for a file** go in a function:
  `read_csv('f.csv', separator => ';', null_values => 'N/A')`. An unknown option
  returns the list of valid ones. With a gigabyte or more of CSV and full timestamps, add
  `try_parse_dates => false` and write `STRPTIME(ts, '%Y-%m-%d %H:%M:%S')`: over 5 times as
  fast.
- `polars --help` has the full reference with examples, and
  `polars -c "SHOW FUNCTIONS LIKE '%date%'"` finds functions.

**The command doesn't read Delta, Iceberg, Excel or databases.** Don't point it
at the Parquet files inside a Delta or Iceberg table: they can hold rows that
were deleted or replaced, so the answer looks right and is wrong. Use Python:

```bash
python -c "
import polars as pl
customers = pl.scan_delta('customers_delta')
print(pl.sql('SELECT plan, COUNT(*) AS n FROM customers WHERE active GROUP BY plan').collect())"
```

## In Python

```python
import polars as pl

orders = pl.scan_parquet("orders/*.parquet")
customers = pl.scan_csv("customers.csv")

top = pl.sql("""
    SELECT c.region, SUM(o.revenue) AS revenue
    FROM orders o JOIN customers c USING (customer_id)
    WHERE o.year = 2026
    GROUP BY c.region
    ORDER BY revenue DESC
""")                                              # a LazyFrame, nothing ran yet
top.filter(pl.col("revenue") > 1_000).collect()   # go on with expressions
```

Frames are found by their Python variable name. `lf.sql("SELECT ... FROM self")`
queries one frame, and `pl.SQLContext(orders=orders)` takes explicit names.
Pass values from users as parameters (Polars 2.2+), never by formatting them
into the text: `pl.sql("... WHERE region = :region", params={"region": region})`.
`references/python-sql.md` has the rest: `COPY`, sinks, macros, `PIVOT`,
databases, and a map of the SQL reference.

## Moving a query from another system

1. Keep the text. CTEs, window functions, `QUALIFY`, `ILIKE`, `FILTER`,
   `GROUP BY ALL`, `PIVOT` and correlated subqueries work, so change only what
   raises. `LATERAL` works too, but not with a `LIMIT` inside: use `QUALIFY`.
2. Point the table names at the data: a file path, a registered frame, or a
   catalog (`analytics.billing.invoices` becomes `'invoices.parquet'`).
3. Run it. On an "unsupported function" error, follow the hint or look the name
   up with `SHOW FUNCTIONS`.
4. Compare row counts and totals with the old system, and check the points below.

## Differences that don't raise an error

These give a wrong answer instead of an error, so check them in every query:

- **Days between dates.** `d2 - d1` is an interval, and casting it to an integer gives
  microseconds. Write `DATE_DIFF('day', d1, d2)` for whole days, or
  `(t2 - t1) / INTERVAL '1 day'` with the fraction. `AVG(t2 - t1)` works the same way.
- **Top N.** `ORDER BY x DESC` puts nulls first, as in PostgreSQL. Add `NULLS LAST`.
- **Halves in amounts.** `ROUND(x, 2)` on a float column and `CAST(x AS DECIMAL(10,2))`
  round a half to the even digit. For halves up, as in accounting, write
  `ROUND(CAST(x AS DECIMAL(18,4)), 2)`.
- **Numbers.** `1.1` is a decimal, `/` on integers returns a float, `1/0` is `inf`, and
  `CAST(2.7 AS INT)` cuts off to 2.
- **Order and time.** Rows come in no fixed order without `ORDER BY`, and
  `DATE_TRUNC` returns a timestamp.

## Iceberg tables in SQL

With Polars 2.2+ and PyIceberg, attach a catalog and use `catalog.namespace.table`
names (2.1 can read them, but not change rows):

```python
ctx = pl.SQLContext()
ctx.register_catalog("lake", catalog)      # a PyIceberg catalog, or its name
ctx.execute("SELECT region, SUM(amount) FROM lake.sales.orders GROUP BY region").collect()
```

`INSERT`, `UPDATE`, `DELETE`, `MERGE INTO`, `CREATE TABLE ... AS`,
`ALTER TABLE`, time travel (`FOR VERSION AS OF`) and compaction
(`CALL lake.system.rewrite_data_files('sales.orders')`) work on these tables.
They change the real table for everyone, and they run at `ctx.execute(...)`, before
any `.collect()`. So first show the user the statement as text, with the number of
rows from a `SELECT COUNT(*)`, unless they asked for exactly that change. On a frame
that you registered yourself, `INSERT`, `UPDATE`, `DELETE` and `CREATE TABLE ... AS`
only change the copy in the context, and the other statements raise. For catalogs that a workspace connects by name,
without cloud keys on this machine, see `polars-nanook`. The `run_sql_query` tool
reads the same `catalog.namespace.table` names, and refuses statements that write.
