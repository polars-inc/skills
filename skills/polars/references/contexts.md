# Contexts

An expression runs inside a context. The context decides which columns and how many rows
come out.

## Contents

`select()`, `with_columns()`, `filter()`, `group_by() + agg()`, `over()`,
`sort()`, `join()`.

| Context | Purpose | Keeps other columns | Row count |
|---|---|---|---|
| `select()` | Project/transform columns | No | Same, 1 for aggregates, or the length of the expressions |
| `with_columns()` | Add/replace columns | Yes | Same |
| `filter()` | Subset rows | Yes | Fewer |
| `group_by().agg()` | Aggregate per group | No | One per group |
| `over()` | Window within another context | Yes | Same |
| `sort()` | Reorder rows | Yes | Same |
| `join()` | Combine two frames | Both sides | Depends on `how` |

---

## select()

Returns only the given columns. A single value is repeated on every row.

```python
lf.select(
    pl.col("name"),
    (pl.col("revenue") - pl.col("cost")).alias("profit"),
    pl.col("age").mean().alias("avg_age"),   # scalar, broadcast
    pl.lit(25).alias("target"),              # literal, broadcast
)
```

One expression can cover many columns: `lf.select(cs.numeric())` or
`lf.select((cs.float() * 1.1).name.suffix("_adj"))`. See "Expression expansion" in
`expressions.md`.

## with_columns()

Adds or replaces columns and keeps the rest. `pl.col("v").mean()` gives the mean of the whole
column on every row. Use `over("group")` for the mean per group.

```python
lf.with_columns(
    (pl.col("quantity") * pl.col("price")).alias("total"),
    pl.col("price").cast(pl.Float64),                # replaces "price"
    pl.col("date").dt.year().alias("year"),
    is_active=(pl.col("status") == "active"),        # kwarg = alias
)
```

Don't loop over columns with one `with_columns` each:

```python
lf.with_columns((pl.col("a", "b", "c") * 2).name.suffix("_scaled"))           # the same for each
lf.with_columns((pl.col(c) * m).alias(f"{c}_s") for c, m in factors.items())  # different for each
```

## filter()

Keeps rows where the boolean expression is true; combine conditions with
`&`, `|`, `~`, each in parentheses.

```python
lf.filter(
    (pl.col("age") >= 18)
    & pl.col("status").is_in(["active", "pending"])
    & pl.col("date").is_between(start, end)
    & ~pl.col("is_deleted")
)
```

Common predicates: `is_in`, `is_between` (inclusive), `is_null`,
`is_not_null`, `str.contains`, `str.starts_with`, `str.ends_with`.

`filter(pl.col("v") > 10)` drops rows where `v` is null. Add `| pl.col("v").is_null()` to keep
them.

## group_by() + agg()

One row per group, with the keys and the aggregations.

```python
lf.group_by("region", "channel").agg(
    pl.col("revenue").sum().alias("revenue"),
    pl.col("revenue").mean().alias("avg_order"),
    pl.col("customer_id").n_unique().alias("customers"),
    pl.len().alias("rows"),
)
```

Grouping keys can be expressions:

```python
lf.group_by(
    (pl.col("date").dt.year() // 10 * 10).alias("decade"),
    (pl.col("height") < 1.7).alias("is_short"),
).agg(pl.len())
```

Aggregation building blocks:

```python
pl.col("v").sum()                   # also: mean, median, std, min, max
pl.col("v").quantile(0.95)          # e.g. 0.95 = 95th percentile
pl.len()                            # rows in group, nulls included
pl.col("v").count()                 # non-null values
pl.col("v").null_count()            # null values in group
pl.col("v").n_unique()              # distinct values in group, null counts as one
pl.col("v").first()                 # also: last(); current row order within group
pl.col("v").implode()               # collect group values into a list
```

Aggregate a part of the group, or count how often something is true:

```python
pl.col("salary").filter(pl.col("level") == "senior").mean()
(pl.col("status") == "active").sum()
```

The X with the highest Y in each group:

```python
lf.group_by("category").agg(top_product=pl.col("product").max_by("revenue"))
```

## over() - window functions

Puts a value per group on every row, and keeps all rows.

```python
lf.with_columns(
    dept_avg=pl.col("salary").mean().over("department"),
    rank_in_cat=pl.col("score").rank("dense", descending=True)
        .over("category"),
    running=pl.col("amount").cum_sum().over("customer_id", order_by="ts"),
    prev_price=pl.col("price").shift(1).over("product_id", order_by="ts"),
    city_total=pl.col("sales").sum().over("country", "city"),
)
```

`cum_sum`, `shift` and `diff` need `order_by=`. That is faster than sorting the frame first.

For the top n per group, use a group-by:
`group_by("country").agg(pl.col("athlete").sort_by("rank").head(3)).explode("athlete")`.

## sort()

```python
lf.sort("date", descending=True)
lf.sort("department", "salary", descending=[False, True])
lf.sort(pl.col("revenue") / pl.col("cost"), descending=True)
lf.sort("value", nulls_last=True)
```

## join()

```python
lf.join(other, on="id", how="inner")
lf.join(other, on=["year", "month"], how="left")
lf.join(other, left_on="id", right_on="user_id", how="left")
lf.join(other, on="id", how="anti")    # rows in lf with no match
lf.join(other, on="id", how="semi")    # rows in lf with a match, lf cols only
```

- A left join gives nulls for rows without a match. Count them with `result.null_count()`.
- More rows than before means that the key isn't unique on the right.
- Joins don't keep row order. Pass `maintain_order="left"`, or `.sort()` the result.
- Filter before the join, not after it.
- "Which X never did Y" is an anti join.
