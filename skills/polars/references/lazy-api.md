# Lazy API: scans, plans, sinks

Start with `scan_*` and end with one `collect()`. Polars then reads only the rows and
columns that the query needs.

## Contents

Starting a query; scan options; schema; plan; executing; sinks; on Polars 1.x.

## Starting a lazy query

```python
lf = pl.scan_csv("data.csv")
lf = pl.scan_parquet("data.parquet")      # also: scan_ndjson, scan_ipc
lf = pl.scan_parquet("events/*.parquet")  # globs scan many files as one
lf = df.lazy()                            # from an eager DataFrame
```

A function that takes and returns a `DataFrame` keeps that signature. Go lazy inside:

```python
def top_regions(df: pl.DataFrame, n: int) -> pl.DataFrame:
    return (
        df.lazy()                                  # wrap
        .filter(pl.col("revenue") > 0)
        .group_by("region")
        .agg(pl.col("revenue").sum().alias("total"))
        .sort("total", descending=True)
        .head(n)
        .collect()                                 # unwrap
    )
```

If a step exists only on `DataFrame`, `.collect()` there and go on with `.lazy()`.

## Scan options

```python
lf = pl.scan_csv(
    "data.csv",
    null_values=["N/A", "NULL", ""],   # become real nulls, not strings
    try_parse_dates=True,              # date strings -> temporal dtypes; 02/01/2024 is 2 January
    infer_schema_length=10_000,        # sample more rows for dtype inference
    schema_overrides={"zipcode": pl.String},  # pin dtypes inference gets wrong
)
```

If a numeric column still arrives as String, look at the values, then extend `null_values`
or use `.cast(pl.Float64, strict=False)`.

`try_parse_dates` is slow for timestamps in large files. Leave it out there, and use
`str.to_datetime("%Y-%m-%d %H:%M:%S")`.

## Schema

```python
lf.collect_schema()          # {name: dtype}, resolves the plan
lf.collect_schema().names()
lf.head(5).collect()         # tiny peek at actual values
```

Run `collect_schema()` before you execute a query: it finds wrong column names and types
without reading the data. For CSV and NDJSON, types are a guess from the first 100 rows. If a
later value doesn't fit, the query raises: raise `infer_schema_length` or set the type with
`schema_overrides`.

## Plan

```python
lf = pl.scan_csv("large.csv").select("a", "b").filter(pl.col("a") > 100)

print(lf.explain())                    # optimized plan as text
print(lf.explain(optimized=False))     # naive plan, for comparison
```

Look for the filter inside the scan, and for `PROJECT 2/47 COLUMNS`. If the filter isn't in
the scan, it depends on a calculated column: filter on source columns where you can.

## Executing

```python
result = lf.collect()                  # optimize + run, returns DataFrame
```

Collect once per query. To debug a long chain, use `lf.head(20).collect()`.

When several queries share a scan, collect them together, so that the shared part runs once.
For follow-up questions, keep the base and extend it.

```python
base = pl.scan_parquet("orders/*.parquet").filter(pl.col("year") == 2024)
by_region = base.group_by("region").agg(pl.col("rev").sum())
by_month = base.group_by(pl.col("date").dt.month()).agg(pl.col("rev").sum())
region_df, month_df = pl.collect_all([by_region, by_month])
```

## Sinks

Write a result that is too large for memory to disk:

```python
lf.sink_parquet("out.parquet")
lf.sink_csv("out.csv")
lf.sink_ndjson("out.ndjson")
```

For out-of-memory errors, read `references/memory.md`.

## On Polars 1.x

This skill targets Polars 2. On 1.x (check `pl.__version__`), adjust:

- `references/memory.md` doesn't apply: older versions spill little or not at all.
  `approx_quantile` doesn't exist either.
- Pass `engine="streaming"` to `collect()` and `pl.collect_all()`; 1.x runs
  on the in-memory engine by default.
- Bin with `cut` / `qcut`: `bin_intervals(breaks, labels=..., right_closed=True)`
  becomes `cut(breaks, labels=...)`, and
  `bin_quantiles(n, labels=..., right_closed=True)` becomes
  `qcut(n, labels=...)`.
- From 1.36, pass `empty_as_null=False` to `explode()`: same result (empty lists produce
  no rows) without a deprecation warning.
- In SQL, numeric literals are `Float64` (`price * 1.1` is `Float64`), and
  errors raise when the query is built rather than at `collect()`.
