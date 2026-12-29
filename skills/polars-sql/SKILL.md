---
name: polars-sql
description: >
  Use Polars for SQL on data files. Load this skill before you start when SQL or
  the terminal meets data files: a query, preview, schema or row count of CSV,
  Parquet, JSON or Delta files from the command line, converting or exporting a
  data file, an analytical SQL query in a script, moving a query from a data
  warehouse or another SQL dialect to files, Iceberg tables in SQL, or joining a
  database table with local files. It uses the `polars` command, or pl.sql in
  Python. Not for tuning queries inside a database server or for schema
  migrations.
license: MIT
metadata:
  author: Polars
  homepage: https://polars.io
compatibility: The `polars` command comes from the polars-cli package (an AVX2
  CPU on x86). SQL in Python requires Python 3.11+ and Polars 2.0+, some
  statements 2.2+.
---

# Polars SQL

SQL runs on the same engine as Polars expressions.

| Situation | Use |
|---|---|
| A question about files, a preview, a conversion, a shell script | the `polars` command |
| Python code, or a mix of SQL and expressions | `pl.sql(...)` |
| Delta, Iceberg, Excel or a database | `pl.scan_delta`, `pl.scan_iceberg`, `pl.read_excel` or `pl.scan_database`, then `pl.sql` |
| Tables in a catalog or files in S3, and you have the tool `run_sql_query` | that tool (skill `polars-nanook`) |
| Data in S3 or a catalog, a scheduled or large job | `pl.sql(...)` with `.remote(ctx)` (skill `polars-nanook`) |

## From the shell

If `polars --version` fails, install the command with `uv tool install polars-cli` or
`pip install polars-cli`. If you can't install it but Python has Polars, use `pl.sql`. If
`polars --help` doesn't list `--format`, upgrade it.

A file is a table: put its path in single quotes. Globs and `s3://`, `gs://`, `az://`,
`https://` and `hf://` paths work too. JSON must have one object per line. Read a JSON array
with `pl.read_json` in Python.

```bash
polars -c "DESCRIBE 'data/orders.parquet'; SELECT * FROM 'data/orders.parquet' LIMIT 5"
polars --format csv -c "
  SELECT country, SUM(amount) AS revenue, COUNT(*) AS orders
  FROM 'data/orders-*.parquet' WHERE status = 'paid'
  GROUP BY country ORDER BY revenue DESC"
polars -c "COPY (SELECT * FROM 'big.csv' WHERE year = 2026) TO 'y2026.parquet'"
```

- **Look first**, with `DESCRIBE` and `LIMIT 5` in one call.
- **Use `--format csv` to read a full result.** The default is a preview of 10 rows and 8
  columns, and can hide an error in a later row.
- **Apply the hint in an error and rerun.** Exit code 0 means that every statement ran.
- **`--read-only` refuses to write files.** SQL from someone else can still read every file
  that this user can, so look at it first.
- **Options go in a function**: `read_csv('f.csv', separator => ';', null_values => 'N/A')`.
- **Look up functions** with `polars -c "SHOW FUNCTIONS LIKE '%date%'"`, and the rest with
  `polars --help`.

**The command doesn't read Delta, Iceberg, Excel or databases.** Don't point it at the Parquet
files inside a Delta or Iceberg table: those can hold deleted rows, so the answer looks right
and is wrong. Use Python:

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

Frames are found by their variable name. `lf.sql("SELECT ... FROM self")` queries one frame,
and `pl.SQLContext(orders=orders)` takes explicit names. Pass values from users as parameters
(Polars 2.2+), never by formatting them into the text:
`pl.sql("... WHERE region = :region", params={"region": region})`.
`references/python-sql.md` has `COPY`, sinks, `PIVOT`, databases and dialect notes.

## Moving a query from another system

1. Keep the text. CTEs, window functions, `QUALIFY`, `ILIKE`, `FILTER`, `GROUP BY ALL`,
   `PIVOT` and correlated subqueries work, so change only what raises.
2. Point the table names at the data: a file path, a registered frame or a catalog.
3. Run it. On an "unsupported function" error, follow the hint or use `SHOW FUNCTIONS`.
4. Compare row counts and totals with the old system, and check the points below.

## Differences that don't raise an error

Check these in every query, because they give a wrong answer instead of an error:

- **Days between dates.** `d2 - d1` is an interval. Write `DATE_DIFF('day', d1, d2)` for whole
  days, or `(t2 - t1) / INTERVAL '1 day'` with the fraction.
- **Top N.** `ORDER BY x DESC` puts nulls first. Add `NULLS LAST`.
- **Halves in amounts.** `ROUND(x, 2)` on a float and `CAST(x AS DECIMAL(10,2))` round a half
  to the even digit. For halves up, as in accounting, write
  `ROUND(CAST(x AS DECIMAL(18,4)), 2)`.
- **Numbers.** `1.1` is a decimal, `/` on integers returns a float, `1/0` is `inf`, and
  `CAST(2.7 AS INT)` gives 2.
- **Order and time.** Rows have no fixed order without `ORDER BY`, and `DATE_TRUNC` returns a
  timestamp.

## Iceberg tables in SQL

With Polars 2.2+ and PyIceberg, attach a catalog and use `catalog.namespace.table`:

```python
ctx = pl.SQLContext()
ctx.register_catalog("lake", catalog)      # a PyIceberg catalog, or its name
ctx.execute("SELECT region, SUM(amount) FROM lake.sales.orders GROUP BY region").collect()
```

`INSERT`, `UPDATE`, `DELETE`, `MERGE INTO`, `CREATE TABLE ... AS`, `ALTER TABLE` and time travel
(`FOR VERSION AS OF`) work too.

**A write changes the real table for everyone, and runs at `ctx.execute(...)`**, before any
`.collect()`. First show the user the statement and the number of rows from a
`SELECT COUNT(*)`, unless they asked for exactly that change. On a frame that you registered
yourself, a write only changes the copy in the context.

For catalogs that a workspace shares by name, without cloud keys on this machine, see
`polars-nanook`.
