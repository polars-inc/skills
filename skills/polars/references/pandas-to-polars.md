# Pandas → Polars Translation

## Contents

General approach; API patterns; parsing date/datetime strings; column
renaming via the `Expr.name` namespace; Polars-specific correctness traps;
`pd.crosstab` → `.pivot()`; logic and algorithmic patterns.

## General approach

Before writing any code:

1. **Understand the data**: inspect input schemas with `.collect_schema()` and clarify what the output shape should be.
2. **Plan the context chain**: decide which contexts are needed and in what order — `filter`, `select`, `with_columns`, `join`, `group_by`, `agg`, `sort`, `concat`, `explode`, `pivot`, `unpivot`, `transpose`, etc.
3. **Find the right expressions**: verify them against the API reference (see the fetch-map in `expressions.md`). `map_elements` and `map_groups` call Python per value or per group and are 10× slower or worse, so use them only when no native expression exists. `map_batches` with a NumPy function is close to native speed, but blocks the optimizer.
4. **Use informative names**: column names and variables should clearly reflect their contents.
5. **Match the output column order**: pandas reorders columns implicitly (`reset_index()` moves the index column to the front; `df["new"] = ...` appends at the end). If the pipeline creates any new column, finish with an explicit `.select(...)` in the pandas result's order.

---

## API patterns

| Avoid | Write | Notes |
|-------|---------|-------|
| `.method([a, b, c])` list form | `.method(a, b, c)` positional args | same result, easier to read: `select`, `with_columns`, `group_by`, `agg`, `sort`, etc. |
| `pl.col("x").sum()` in `.agg()` | `pl.sum("x")` | top-level shorthand |
| `pl.col("x").mean()` in `.agg()` | `pl.mean("x")` | top-level shorthand |
| `(col >= a) & (col < b)` | `col.is_between(a, b, closed="left")` | for date ranges (half-open) |
| `(col >= a) & (col <= b)` | `col.is_between(a, b)` | for numeric ranges (closed) |
| Rounding that the pandas code doesn't do | the same precision as the original | round only where pandas rounds, or for display: otherwise the results no longer match |
| `join_asof(..., tolerance=pl.duration(minutes=5))` | `join_asof(..., tolerance=timedelta(minutes=5))` | `tolerance` takes a `datetime.timedelta`, a string such as `"5m"` or a number, not a Polars duration expression |
| `pd.cut(df["age"], bins=[0, 17, 24, 34, 44, 54, 120], labels=[...6...])` | `pl.col("age").bin_intervals([17, 24, 34, 44, 54], labels=[...6...], right_closed=True)` | `bin_intervals` takes only interior breakpoints: `n` breaks → `n+1` bins/labels, outer bounds implicit (pandas `bins=` includes both). `right_closed=True` matches pandas `(a, b]` bins. Values outside the outer bounds become NaN in pandas but land in the first or last bin here: filter them out if they can occur. `pd.qcut(s, 4)` → `bin_quantiles(4, labels=[...], right_closed=True)` |
| Translating a per-column loop: `for c in cols: df[c] = df[c] * 2` | `lf.with_columns(pl.col(cols) * 2)` | expression expansion — one expression covers the whole set; add `.name.suffix("_x")` to create new columns instead of replacing. Same for `df[cols].fillna(0)` → `pl.col(cols).fill_null(0)` |
| `col.str.capitalize()` | `col.str.slice(0, 1).str.to_uppercase() + col.str.slice(1).str.to_lowercase()` | there is no `str.capitalize`. `str.to_titlecase()` is **not** a substitute — it upcases every word, so `"at_home"` becomes `"At_Home"`, not `"At_home"` |
| `col.interpolate(limit=n)` | `col.interpolate()` — Polars has no `limit` | do not hand-roll the limit with a UDF; `forward_fill(limit=n)` *does* take one. pandas also fills trailing gaps with the last value: add `.forward_fill()` to match |
| `s.quantile(0.25)` carried over | `pl.col("x").quantile(0.25, "linear")` | pandas interpolates; the Polars default takes the nearest value, so 1, 2, 3, 4 gives 2.0 instead of 1.75 |
| `.fill_null(0)` for `fillna(0)` on data with NaN | `.fill_nan(None).fill_null(0)` | `NaN` isn't null in Polars, and `fill_null` leaves it in place |
| Column order drift after `with_columns`/`drop` | Finish with an explicit `.select(...)` in pandas order | see General approach, item 5 |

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

## Column renaming — use `Expr.name` namespace instead of lambdas

Prefer the built-in `name` namespace over `rename()` with a lambda or dict comprehension.

| Pattern | Instead of | Use |
|---------|-----------|-----|
| Add prefix to all selected columns | `.rename({c: f"prefix_{c}" for c in cols})` | `pl.col(cols).name.prefix("prefix_")` |
| Add suffix to all selected columns | `.rename({c: f"{c}_suffix" for c in cols})` | `pl.col(cols).name.suffix("_suffix")` |
| Lowercase all column names | `df.rename(str.lower)` / lambda | `pl.col("*").name.to_lowercase()` (in `select`) |
| Uppercase all column names | lambda | `pl.col("*").name.to_uppercase()` |
| Rename with arbitrary function | `.rename(lambda c: fn(c))` | `pl.col(...).name.map(fn)` |
| Keep the column's name when a literal comes first | `(10 / pl.col("a")).alias("a")` | `(pl.lit(10) / pl.col("a")).name.keep()`. Elsewhere the name stays by itself |
| Add prefix to struct fields | manual struct manipulation | `pl.col("s").name.prefix_fields("prefix_")` |
| Add suffix to struct fields | manual struct manipulation | `pl.col("s").name.suffix_fields("_suffix")` |
| Rename struct fields with function | manual struct manipulation | `pl.col("s").name.map_fields(fn)` |

`name.prefix` / `name.suffix` / `name.to_lowercase` / `name.to_uppercase` are especially useful inside `.select()` to bulk-rename without building a dict (in `.with_columns()` they add renamed copies):

```python
# Instead of:
df.select([pl.col(c).alias(f"raw_{c}") for c in df.columns])

# Write:
df.select(pl.all().name.prefix("raw_"))
```

---

## Polars-specific correctness traps

| Wrong | Correct | Notes |
|-------|---------|-------|
| `float(bool_series.sum()) / len(df)` | `bool_series.sum() / df.height` | Polars division already returns float; use `.height` not `len()` for row count |
| `float(int_expr / int_expr)` | `int_expr / int_expr` | Polars strict typing: int ÷ int → float automatically, no `float()` cast needed |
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
| SQL `WHERE key IN (SELECT ...)` / `EXISTS` | inner join + `.unique()` | `.join(subquery, on=key, how="semi")` |
| SQL `NOT EXISTS` | left join + null filter | `.join(subquery, on=key, how="anti")`. For `NOT IN`, drop null keys on both sides first; if the subquery holds a null, SQL's `NOT IN` returns no rows at all |
| Multiple AND filter conditions | multiple chained `.filter()` calls | single `.filter(cond1 & cond2 & cond3)` or `.filter(cond1, cond2, cond3)` — positional args = AND |
| Multiple OR filter conditions | | single `.filter(cond1 \| cond2)` |
| Scalar threshold from a subquery | `.select(...).item()` → Python scalar | cross-join the subquery and compare column-to-column — stay lazy |
| Filter rows against an aggregate of the same frame | extract scalar with `.item()`, then filter | aggregations broadcast inside `filter`: `.filter(pl.col("x") > pl.col("x").quantile(0.9))` |
| Annotate rows with group-level aggregates (pandas: aggregate + merge back, or `transform`) | `group_by().agg()` + join back | window expression: `expr.over(keys)` inside `with_columns`; for time buckets `expr.over(pl.col(ts).dt.truncate("5m"))` |
| Dict lookup per value | `map_elements(lambda v: mapping[v])` | `.replace_strict(mapping)` — stays in the engine, about 10× faster; raises on unmapped values like the lambda (pass `default=` to map misses instead) |
| `SUM(CASE WHEN cond THEN val ELSE 0 END)` | separate `_tmp` column + drop | inline: `pl.when(cond).then(val).otherwise(0).sum()` inside `.agg()` |
| Same table joined twice (e.g. nation as supplier_nation and customer_nation) | filter into two frames + `pl.concat` | filter to `.is_in([v1, v2])`, join the frame twice with column aliases, then filter valid direction combos |
