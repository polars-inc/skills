# From Question to Query: Insight Recipes

Complete queries for common questions about data. Adapt the column names. `lf` is a
LazyFrame, for example
`lf = pl.scan_csv("data.csv", try_parse_dates=True, null_values=["N/A", ""])`.

## Contents

Top N by Y; top N per group; change vs. previous period; share of total;
distribution; trend over time (resampling); conditional breakdown;
above/below group average; distinct counts; sanity checks before presenting
an answer.

---

## "What are the top N X by Y?"

```python
(
    lf.group_by("product")
    .agg(pl.col("revenue").sum().alias("total_revenue"))
    .top_k(10, by="total_revenue")
    .sort("total_revenue", descending=True)
    .collect()
)
```

`top_k` doesn't sort the whole frame. The last sort only orders the rows you show.

## "Top N per group" (top 3 products per region)

```python
(
    lf.group_by("region", "product")
    .agg(pl.col("revenue").sum().alias("total"))
    .filter(
        pl.col("total").rank("dense", descending=True).over("region") <= 3
    )
    .sort("region", "total", descending=[False, True])
    .collect()
)
```

## "How did X change vs. the previous period?"

```python
(
    lf.group_by(pl.col("date").dt.truncate("1mo").alias("month"))
    .agg(pl.col("revenue").sum().alias("revenue"))
    .sort("month")
    .with_columns(
        prev=pl.col("revenue").shift(1),
    )
    .with_columns(
        growth_pct=(pl.col("revenue") / pl.col("prev") - 1) * 100,
    )
    .collect()
)
```

Per-group variant: `.shift(1).over("region", order_by="month")`. `shift` takes the
previous row, so a month without data compares with the wrong one: check that
every period is there. An unfinished last period always looks like a drop, so
leave it out or say so. State the definition you used in the answer.

## "What share does each X have of the total?"

```python
(
    lf.group_by("category")
    .agg(pl.col("revenue").sum().alias("revenue"))
    .with_columns(
        share_pct=pl.col("revenue") / pl.col("revenue").sum() * 100
    )
    .sort("share_pct", descending=True)
    .collect()
)
```

For the share within a group, divide by `pl.col("revenue").sum().over("region")`.

## "What does the distribution of X look like?"

```python
# Five-number-style summary per group
(
    lf.group_by("segment")
    .agg(
        pl.col("order_value").min().alias("min"),
        pl.col("order_value").quantile(0.25).alias("p25"),
        pl.col("order_value").median().alias("median"),
        pl.col("order_value").quantile(0.75).alias("p75"),
        pl.col("order_value").max().alias("max"),
        pl.len().alias("n"),
    )
    .sort("segment")
    .collect()
)

# Binning: quartiles with bin_quantiles; fixed edges with
# bin_intervals([50, 100, 500], labels=[...4 labels...], right_closed=True)
(
    lf.with_columns(
        bucket=pl.col("order_value").bin_quantiles(
            4, labels=["q1", "q2", "q3", "q4"], right_closed=True
        )
    )
    .group_by("bucket")
    .agg(pl.len().alias("n"), pl.col("order_value").mean().alias("avg"))
    .sort("bucket")
    .collect()
)
```

## "How does X trend over time?" (resampling)

```python
(
    lf.sort("ts")
    .group_by_dynamic("ts", every="1w")
    .agg(
        pl.col("revenue").sum().alias("revenue"),
        pl.col("order_id").drop_nulls().n_unique().alias("orders"),
    )
    .collect()
)
```

Always sort first: unsorted input gives wrong windows without an error. `every` takes `"1d"`,
`"1w"`, `"1mo"`, `"1q"` or `"1y"`. Add `group_by=` for one series per category.

## "Break X down by whether/which ..." (conditional breakdown)

```python
(
    lf.group_by("region")
    .agg(
        pl.col("amount").filter(pl.col("status") == "paid")
            .sum().alias("paid"),
        pl.col("amount").filter(pl.col("status") == "pending")
            .sum().alias("pending"),
        (pl.col("status") == "refunded").sum().alias("refund_count"),
    )
    .sort("region")
    .collect()
)
```

## "Which X are above/below their group average?" (window)

```python
(
    lf.with_columns(
        dept_avg=pl.col("salary").mean().over("department"),
    )
    .filter(pl.col("salary") > pl.col("dept_avg"))
    .select("name", "department", "salary", "dept_avg")
    .collect()
)
```

## "How many distinct X ...?" / quick counts

```python
(
    lf.group_by("region")
    .agg(
        pl.len().alias("rows"),
        pl.col("customer_id").drop_nulls().n_unique().alias("customers"),
        pl.col("order_id").null_count().alias("missing_orders"),
    )
    .sort("region")
    .collect()
)
```

`pl.len()` counts rows, `.count()` counts values that aren't null, and `n_unique()` counts
null as a value, so drop the nulls first.

---

## Sanity checks before presenting an answer

```python
result = query.collect()

result.height                      # plausible number of rows?
result.null_count()                # unexpected nulls from a join or cast?
lf.select(pl.len()).collect()      # input row count for a gut check
```

- More rows after a join: the key isn't unique on the right.
- A mean that is null or a sum that is 0: only nulls were left after the filter or a cast with
  `strict=False`. Look at the raw values, and clean them in the scan with `null_values=[...]`.
