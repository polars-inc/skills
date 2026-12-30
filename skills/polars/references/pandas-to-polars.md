# From pandas to Polars

## Contents

One chained query; before you port; API patterns; parsing dates; renaming columns;
differences in results; `pd.crosstab`; logic patterns.

## One chained query, not pandas steps

The most common mistake in a port is Polars written the pandas way: read the whole file, then
one statement per step, each on a full DataFrame. It runs, but Polars can't optimize across the
steps. Write the pipeline as one lazy chain. Polars then sees the whole query, reads only the
columns and rows that the result needs, and keeps no intermediate frames in memory.

```python
# pandas style: every line runs at once, on all rows and all columns
df = pl.read_csv("orders.csv")
df = df.filter(pl.col("status") == "paid")
df = df.with_columns(total=pl.col("quantity") * pl.col("price"))
out = df.group_by("region").agg(pl.col("total").sum())
out = out.sort("total", descending=True)

# Polars: one lazy chain, optimized as a whole
out = (
    pl.scan_csv("orders.csv")
    .filter(pl.col("status") == "paid")
    .with_columns(total=pl.col("quantity") * pl.col("price"))
    .group_by("region")
    .agg(pl.col("total").sum())
    .sort("total", descending=True)
    .collect()
)
```

- `pd.read_csv` becomes `pl.scan_csv`, and the query ends with one `.collect()` or a sink.
- Don't translate line by line. Read what the pandas code computes, then write that as one
  query.
- A step that you want to name stays lazy: `paid = orders.filter(...)`, without `.collect()`.
  When several outputs share it, run them together with `pl.collect_all`.
- A loop over rows or groups becomes an expression, usually with `.over()`.

## Before you port

1. **Look at the data**: `.collect_schema()` on the inputs, and the shape of the output.
2. **Use expressions** instead of `apply`. If you don't know the expression, look it up (`expressions.md`). `map_elements` and `map_groups` are 10× slower or worse, so use them only when no expression exists.
3. **Match the output column order**: pandas reorders columns implicitly (`reset_index()` moves the index column to the front; `df["new"] = ...` appends at the end). If the pipeline creates any new column, finish with an explicit `.select(...)` in the pandas result's order.

---

## API patterns

| Avoid | Write | Notes |
|-------|---------|-------|
| `(col >= a) & (col < b)` | `col.is_between(a, b, closed="left")` | for date ranges (half-open) |
| `(col >= a) & (col <= b)` | `col.is_between(a, b)` | for numeric ranges (closed) |
| Rounding that the pandas code doesn't do | the same precision as the original | round only where pandas rounds, or for display: otherwise the results no longer match |
| `join_asof(..., tolerance=pl.duration(minutes=5))` | `join_asof(..., tolerance=timedelta(minutes=5))` | `tolerance` takes a `datetime.timedelta`, a string such as `"5m"` or a number, not a Polars duration expression |
| `pd.cut(df["age"], bins=[0, 17, 24, 34, 44, 54, 120], labels=[...6...])` | `pl.col("age").bin_intervals([17, 24, 34, 44, 54], labels=[...6...], right_closed=True)` | `bin_intervals` takes only interior breakpoints: `n` breaks → `n+1` bins/labels, outer bounds implicit (pandas `bins=` includes both). `right_closed=True` matches pandas `(a, b]` bins. Values outside the outer bounds become NaN in pandas but land in the first or last bin here: filter them out if they can occur. `pd.qcut(s, 4)` → `bin_quantiles(4, labels=[...], right_closed=True)` |
| Translating a per-column loop: `for c in cols: df[c] = df[c] * 2` | `lf.with_columns(pl.col(cols) * 2)` | add `.name.suffix("_x")` to create new columns instead of replacing. Same for `df[cols].fillna(0)` → `pl.col(cols).fill_null(0)` |
| `col.str.capitalize()` | `col.str.slice(0, 1).str.to_uppercase() + col.str.slice(1).str.to_lowercase()` | `str.to_titlecase()` is not the same: it turns `"at_home"` into `"At_Home"` |
| `col.interpolate(limit=n)` | `col.interpolate()` — Polars has no `limit` | do not hand-roll the limit with a UDF; `forward_fill(limit=n)` *does* take one. pandas also fills trailing gaps with the last value: add `.forward_fill()` to match |
| `s.quantile(0.25)` carried over | `pl.col("x").quantile(0.25, "linear")` | pandas interpolates; the Polars default takes the nearest value, so 1, 2, 3, 4 gives 2.0 instead of 1.75 |
| `.fill_null(0)` for `fillna(0)` on data with NaN | `.fill_nan(None).fill_null(0)` | `NaN` isn't null in Polars, and `fill_null` leaves it in place |

---

## Parsing date/datetime strings

pandas `pd.to_datetime(col)` infers formats. In Polars, `str.to_datetime()` infers ISO-like formats such as `2018-01-01T00:00:00`. For everything else pass the format, because two cases differ from pandas:

- `01/02/2018` is 1 February in Polars and 2 January in pandas, and nothing raises. Write `str.to_datetime("%m/%d/%Y")`.
- Strings with `Z` or an offset raise without a time zone. Write `str.to_datetime(time_zone="UTC")`, which converts them to UTC.

| Wrong | Correct | Notes |
|-------|---------|-------|
| `str.to_date()` on datetime-shaped strings | `str.to_datetime()` | `str.to_date()` raises `ComputeError` unless the strings are pure dates like `"2018-01-01"` |
| `str.to_date()` to get day precision | `str.to_datetime().dt.truncate("1d")` (or `.dt.date()` for a `Date` dtype) | parse first, reduce precision second |
| pandas `format="…%f"` carried over verbatim | translate `.%f` → `%.f`, the dot included: `"%S.%f"` → `"%S%.f"` | pandas `%f` is microseconds; chrono `%f` is nanoseconds — `%.f` parses `.123456`, with its dot. Most other directives carry over verbatim. |

```python
# pandas — strings like "2018-01-01T00:00:00"
weather["date"] = pd.to_datetime(weather["date"])

# Wrong: ComputeError: could not find an appropriate format to parse dates
weather.with_columns(pl.col("date").str.to_date())

# Correct
weather.with_columns(pl.col("date").str.to_datetime())
```

---

## Renaming columns

`rename()` with a dict works as in pandas. For a set of columns, use `.name`:

```python
df.select(pl.all().name.prefix("raw_"))               # also: name.suffix, name.map(fn)
df.select(pl.all().name.to_lowercase())               # also: name.to_uppercase
```

In `with_columns()` these add renamed copies.

---

## Differences in results

| Wrong | Correct | Notes |
|-------|---------|-------|
| `round(row['col'], n)` inside `iter_rows()` loop | `.agg(pl.col(...).mean().round(n))` then `row['col']` directly | Python `round()` raises `TypeError` on `None`; round inside the expression instead |
| Assuming null keys behave as in pandas | `group_by(...)` after `.drop_nulls(key)`, `join(..., nulls_equal=True)` | pandas drops null keys in `groupby` and matches them in `merge`; Polars keeps them as a group and doesn't match them in joins |
| Relying on row order after `merge` / `groupby` | `.sort(...)` at the end, or `join(..., maintain_order="left")` | pandas keeps the left order in a left merge and sorts `groupby` keys; Polars joins and group-bys return rows in no guaranteed order |

---

## `pd.crosstab` → `.pivot()` with `aggregate_function="len"`

```python
# pandas
pd.crosstab(df["age_group"], df["activity_quartile"])

# Polars
(
    lf.pivot(
        on="activity_quartile",
        on_columns=["q1", "q2", "q3", "q4"],
        index="age_group",
        values="activity_quartile",
        aggregate_function="len",
    )
    .sort("age_group")
    .collect()
)
```

Key details:
- A lazy `pivot` needs `on_columns=`: the output columns, in order. When the values aren't known up front, get them with `lf.select(pl.col("activity_quartile").unique().sort()).collect().to_series()`.
- Passing the **same column to `on` and `values`** works — no throwaway/sentinel column needed.
- `aggregate_function="len"` produces **zeros** for empty cells, not nulls, and so does `"sum"` — no `.fill_null(0)` needed (unlike `"first"`, `"mean"`, etc.).
- Pivot rows come back in no guaranteed order; `.sort()` on the index matches pandas.

---

## Logic and algorithmic patterns

| Scenario | Avoid | Write |
|----------|-------|---------|
| Keep rows whose key is in another frame: `df[df.key.isin(other.key)]` | inner join + `.unique()` | `.join(other, on="key", how="semi")`. pandas `isin` also matches a missing key with a missing key: add `nulls_equal=True` for that |
| Keep rows whose key is not in another frame: `df[~df.key.isin(other.key)]` | left join + null filter | `.join(other, on="key", how="anti")`, with `nulls_equal=True` to treat missing keys as pandas does |
| A threshold computed from another frame | `.select(...).item()` → Python scalar | cross-join the one-row frame and compare column with column: the query stays lazy |
| Filter rows against an aggregate of the same frame | extract scalar with `.item()`, then filter | aggregations broadcast inside `filter`: `.filter(pl.col("x") > pl.col("x").quantile(0.9))` |
| Annotate rows with group-level aggregates (pandas: aggregate + merge back, or `transform`) | `group_by().agg()` + join back | window expression: `expr.over(keys)` inside `with_columns`; for time buckets `expr.over(pl.col(ts).dt.truncate("5m"))` |
| Dict lookup per value | `map_elements(lambda v: mapping[v])` | `.replace_strict(mapping)` — stays in the engine, about 10× faster; raises on unmapped values like the lambda (pass `default=` to map misses instead) |
| Sum only the rows that meet a condition: `df[cond].groupby(k)["val"].sum()` | a temporary column that you drop again | `pl.col("val").filter(cond).sum()` inside `.agg()` |
