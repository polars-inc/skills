# SQL in Python

Polars runs SQL on the same lazy engine as expressions: a query compiles to
the same optimized plan, so it is as fast as the equivalent expression chain,
streams and spills the same way, and runs on Polars Nanook unchanged.

## Contents

Entry points; parameters; mixing SQL and expressions; writing results;
Iceberg catalogs; dialect notes; newer SQL features; querying databases; SQL reference map.

## Entry points

Each returns a `LazyFrame`: build the query, then `.collect()` once. Load
files with `pl.scan_*` and reference the frame by name in SQL.

```python
orders = pl.scan_parquet("orders/*.parquet")
customers = pl.scan_csv("customers.csv")

# frames referenced by Python variable name (locals included)
pl.sql("""
    SELECT c.region, SUM(o.revenue) AS revenue
    FROM orders o JOIN customers c USING (customer_id)
    WHERE o.year = 2026
    GROUP BY c.region
    ORDER BY revenue DESC
""").collect()

# one frame, referenced as `self`
lf.sql("SELECT region, price FROM self WHERE price > 10").collect()

# explicit table names
ctx = pl.SQLContext(orders=orders, customers=customers)
ctx.execute("SELECT * FROM orders LIMIT 5").collect()
```

`DataFrame.sql()` returns a `DataFrame`; the other entry points return a
`LazyFrame`. Syntax errors raise when the query is built; unknown columns
and unsupported functions surface at `collect_schema()` or `collect()`, so
run `.collect_schema()` before executing.

## Parameters (Polars >= 2.2)

Pass user-supplied values as parameters, never by formatting them into the
query string. A parameter is bound as a literal, so it cannot inject SQL:

```python
pl.sql("SELECT * FROM orders WHERE revenue > $1 AND region = $2",
       params=[100, "EU"])
pl.sql("SELECT * FROM orders WHERE region = :region", params={"region": "EU"})
```

`?` and `$1` take a list; `:name` and `$name` take a dict. `lf.sql()` and
`SQLContext.execute()` accept `params=` too.

## Mixing SQL and expressions

A SQL result is an ordinary `LazyFrame`: continue with expressions where
that is simpler, and the whole chain still optimizes as one plan.
`pl.sql_expr("price * qty AS total")` puts a single SQL expression inside
`select()` or `with_columns()`.

## Writing results and large data

SQL results stream and spill like any lazy query
(memory limits are in the `polars` skill). For results larger than memory, sink instead of
collecting:

```python
pl.sql("SELECT ... FROM orders").sink_parquet("out.parquet")
```

On Polars >= 2.2, SQL can write files itself with `COPY ... TO`. The statement is
lazy: nothing is written until `.collect()`, which returns an empty frame. It
replaces an existing file without asking. `COPY ... FROM` adds the rows of a file to
a registered table, right at `execute()`.

```python
ctx.execute("COPY (SELECT * FROM orders WHERE year = 2026) TO 'y2026.parquet'").collect()
ctx.execute("COPY orders FROM 'more_orders.csv' (HEADER true)")
```

The format comes from `(FORMAT parquet|csv|ipc|ndjson)` or the file
extension. The path must be a string literal, not a parameter; for a path
built at runtime, call `.sink_parquet(path)` on the query instead. `SQLContext(allow_file_reads=False, allow_file_writes=False)`
blocks file access when the SQL comes from untrusted users. Don't attach a catalog
to such a context: the flags don't cover its tables.

`CREATE TABLE t AS SELECT ...`, `INSERT`, `UPDATE`, `DELETE` and
`CREATE VIEW` on a table that you registered change only the copy in the
`SQLContext`, never the source frames or files. On a table in an attached Iceberg
catalog (next section) they change the real table. A catalog can't hold views.

## Iceberg catalogs (Polars >= 2.2)

Needs `pip install 'polars[iceberg,pyarrow]'`, and for Glue also `'pyiceberg[glue]'`.
`register_catalog` is unstable, so it can change in a release.

```python
from pyiceberg.catalog import load_catalog

ctx = pl.SQLContext()
ctx.register_catalog("lake", load_catalog("glue", type="glue"))
ctx.execute("SELECT * FROM lake.sales.orders LIMIT 5").collect()
ctx.execute("SELECT snapshot_id, operation FROM lake.sales.orders$snapshots").collect()
ctx.execute("""
    MERGE INTO lake.sales.orders t
    USING updates s ON t.order_id = s.order_id
    WHEN MATCHED THEN UPDATE SET amount = s.amount
    WHEN NOT MATCHED THEN INSERT (order_id, region, amount)
        VALUES (s.order_id, s.region, s.amount)
""")                           # runs now; `updates` is a frame registered in ctx
```

- `INSERT *` in a `MERGE` isn't supported: list the columns.
- Time travel: `FOR VERSION AS OF <snapshot_id>` and
  `FOR TIMESTAMP AS OF '2026-01-31'` after the table name.
- Maintenance: `CALL lake.system.rewrite_data_files('sales.orders')`.
- **A write runs at `ctx.execute(...)`, not at `.collect()`.** Nothing reports how
  many rows changed, so count them first with a `SELECT`. `params=` doesn't work in
  these statements.
- Each change of rows is a new snapshot, so time travel can read the old rows back.
  `DROP TABLE` can't be undone.

## Dialect notes

Polars SQL follows PostgreSQL, with a few differences. CTEs, joins,
subqueries, window functions, `QUALIFY` and set operations all work, up to the
TPC-H and TPC-DS query sets. Things to know:

- Numeric literals without an exponent are typed as Decimal, as in
  PostgreSQL: an integer or Decimal column times `1.1` returns `Decimal`
  (a Float64 column times `1.1` stays Float64). Write `1.1::DOUBLE` or
  `1.1e0` for `Float64`.
- Unlike PostgreSQL, `/` on integers returns `Float64`; use `DIV(a, b)` for
  integer division.
- `DATE_TRUNC('month', d)` returns a `Datetime`, even for a `Date` column.
  Write `DATE_TRUNC('month', d)::DATE` when you want a `Date`.
- `ASOF JOIN` takes the comparison of times in `MATCH_CONDITION (t.ts >= q.ts)`, and
  the equal keys after it: `ON t.symbol = q.symbol`. Without the keys it matches rows
  of different symbols.
- Select aliases can be reused later in the same `SELECT`:
  `SELECT v * 2 AS d, d + 1 AS e`.
- On "unsupported function", look the name up in the map below or run
  `SHOW FUNCTIONS LIKE 'date%'` rather than guessing an alternative.

These raise in Polars 2.2. Write the right column instead:

| Raises | Works |
|---|---|
| `EXTRACT(EPOCH FROM (t2 - t1))` | `(t2 - t1) / INTERVAL '1 second'` |
| `DATEDIFF(day, a, b)` | `DATEDIFF('day', a, b)`, with quotes |
| `DAYNAME(ts)`, `MONTHNAME(ts)` | `STRFTIME(ts, '%A')`, `STRFTIME(ts, '%B')` |
| `LAST_DAY(d)` | `(DATE_TRUNC('month', d) + INTERVAL '1 month' - INTERVAL '1 day')::DATE` |
| `TIME_BUCKET`, `DATE_BIN` for 15 minutes | `DATE_TRUNC('hour', ts) + INTERVAL '15 minutes' * (EXTRACT(MINUTE FROM ts) / 15)::INT` |
| `JSON_EXTRACT(j, '$.a')`, `JSON_VALUE` | `j ->> 'a'` |
| `LATERAL (... ORDER BY ts DESC LIMIT 1)` | a join with `QUALIFY ROW_NUMBER() OVER (PARTITION BY k ORDER BY ts DESC) = 1` |
| `DISTINCT ON (k) k, id ... ORDER BY k, ts` | the same with `ts` in the `SELECT`, or `QUALIFY` as above |
| `CROSS JOIN UNNEST(o.tags) AS u(t)` | `CROSS JOIN UNNEST(o.tags) AS t`, then use `t` |

## Newer SQL features

Check `pl.__version__` before using these: older versions raise.

- **2.1:** `DATE_TRUNC('month', ts)`, `WITH RECURSIVE`, `ASOF JOIN`,
  `GENERATE_SERIES` / `RANGE` as table functions, also with an `INTERVAL` step.
- **2.2:** `params=`; `COPY`, `INSERT`, `UPDATE`, `CREATE VIEW`, `DESCRIBE <table>`,
  `SHOW FUNCTIONS`; `CREATE MACRO`; `PIVOT` / `UNPIVOT`; `LATERAL` (no `LIMIT` inside); a file path in
  `FROM`; select aliases reused in the same `SELECT`; `allow_file_reads` and
  `allow_file_writes`; fast null-safe joins on `a.id IS NOT DISTINCT FROM b.id`.

```sql
-- date spine for gap-filling; returns timestamps, so cast with d::DATE
SELECT * FROM GENERATE_SERIES(DATE '2026-01-01', DATE '2026-03-31', INTERVAL '1 day') AS cal(d)

-- wide table, one column per region (2.2); every column not named in
-- PIVOT becomes a group key, so select only the ones you need first
SELECT * FROM (SELECT month, region, revenue FROM sales)
PIVOT (SUM(revenue) FOR region IN ('EU', 'US'))
```

## Querying databases

`pl.scan_database` (Polars >= 2.2, unstable) returns a `LazyFrame` over a
table or query in an external database. Selected columns, a `head()` and simple
filters directly on the scan are pushed into the SQL sent to the database (a column
against a fixed value, `is_in`, `is_null`, `is_between`); `explain()` shows that SQL.
A filter on a calculation, such as `amount * 2 > 5`, runs in Polars. Group-bys, joins and aggregations are **not**
pushed down: Polars fetches the filtered rows and aggregates them itself.

```python
uri = "postgresql://user@host/db"
lf = pl.scan_database("orders", uri)          # table name or query
(
    lf.filter(pl.col("status") == "paid")     # pushed to the database
    .group_by("region")                       # runs in Polars
    .agg(pl.col("amount").sum())
    .collect()
)

# large table, small result: let the database aggregate
pl.scan_database(
    "SELECT region, SUM(amount) AS amount FROM orders WHERE status = 'paid' GROUP BY region",
    uri,
).collect()
```

- Install with `pip install 'polars[database]'`. The extra adds the
  `polars-database` plugin and the ADBC, ConnectorX and SQLAlchemy backends.
- `connection` accepts a URI (`scheme+driver://` picks the driver), a
  SQLAlchemy engine, a live DB-API connection, or a zero-argument factory.
- Bind values with `params=`. That needs a SQLAlchemy or DB-API connection, or a URI
  with `driver="sqlalchemy"`: the ADBC and ConnectorX drivers don't take it.
- `pl.io.database.show_drivers()` lists the supported dialects.
- On Polars < 2.2, use eager `pl.read_database(query, connection)` or
  `pl.read_database_uri(query, uri)`. Push the filters and columns into
  the query yourself, then call `.lazy()` on the result.

Docs: `https://docs.polars.io/api/python/stable/reference/api/polars.scan_database.html`.

## SQL reference map

Fetch `https://docs.polars.io/api/python/stable/reference/sql/<slug>`:

| Need | Slug |
|---|---|
| Clauses: `SELECT`, `JOIN`, `GROUP BY`, `QUALIFY`, `ORDER BY`, `LIMIT` | `clauses.html` |
| `UNION`, `EXCEPT`, `INTERSECT` | `set_operations.html` |
| `CREATE TABLE`/`VIEW`/`MACRO`, `COPY`, `INSERT`, `UPDATE`, `EXPLAIN`, `SHOW TABLES`, `UNNEST`, `GENERATE_SERIES` | `table_operations.html` |
| Functions: `aggregate`, `array`, `bitwise`, `conditional`, `math`, `string`, `temporal`, `trigonometry`, `types`, `window` | `functions/<category>.html` |
| Operators | `operators/index.html` |
| `pl.sql`, `SQLContext`, `sql_expr` | `python_api.html` |
