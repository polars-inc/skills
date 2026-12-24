# From PySpark to Polars on Nanook

A batch job that reads files or Iceberg tables, transforms them and writes the
result moves well: rewrite the transformation as one lazy query and submit it
with `.remote(ctx)`. There is no session to configure or to keep alive.

## Contents

API map; differences that don't raise; replace existing output; sizing; what doesn't
move; steps.

## API map

| PySpark | Polars |
|---|---|
| `SparkSession...getOrCreate()` | `pn.ComputeContext(...)` |
| `spark.read.parquet("s3://b/orders/")` | `pl.scan_parquet("s3://b/orders/**/*.parquet", hive_partitioning=True)` |
| `spark.table("sales.orders")` (Iceberg) | `pl.scan_iceberg("sales.orders", catalog="...")` |
| `df.filter(F.col("x") == 1)` | `lf.filter(pl.col("x") == 1)` |
| `df.withColumn("y", ...)` | `lf.with_columns(y=...)` |
| `df.groupBy("a").agg(F.sum("x").alias("s"))` | `lf.group_by("a").agg(s=pl.col("x").sum())` |
| `F.countDistinct("id")` | `pl.col("id").drop_nulls().n_unique()` |
| `F.broadcast(small)` | nothing: the engine decides |
| `F.to_date("ts")` | `pl.col("ts").dt.date()`, or `.str.to_date()` when `ts` is text (with a time in it: `.str.to_datetime().dt.date()`) |
| `F.sum("x").over(Window.partitionBy("a"))` | `pl.col("x").sum().over("a")` |
| `F.sum("x").over(w.orderBy("d").rowsBetween(-6, 0))` | `pl.col("x").rolling_sum(7, min_samples=1).over("a", order_by="d")` |
| `F.row_number().over(w)` | `pl.int_range(1, pl.len() + 1).over("a", order_by="d")` |
| `F.lag("x").over(w)` | `pl.col("x").shift(1).over("a", order_by="d")` |
| `spark.sql("...")` | `pl.sql("...")` |
| `df.write.partitionBy("c").parquet(path)` | `.remote(ctx).sink_parquet(pl.PartitionBy(path, key="c")).await_result()` |
| `df.cache()` | nothing: a reused part of one query runs once. Between queries, `.await_and_scan()` |

## Differences that don't raise

- `n_unique()` counts null as a value and `countDistinct` doesn't.
- `rolling_sum(7)` gives null for the first 6 rows. `rowsBetween(-6, 0)` gives a
  partial sum, so pass `min_samples=1`.
- Spark's `sum` over only nulls is null, and Polars' is 0.
- Integer division: `/` returns a float in both. For Spark's `div`, or a cast to
  int, use `(a / b).cast(pl.Int64)`, which cuts off the decimals like Spark. `//`
  rounds down, which is different for negative numbers.
- `mode("overwrite")` clears the target first. A sink to a directory doesn't: files that
  the new run doesn't write stay, and readers then mix old and new rows. See the next
  section.
- Row order isn't kept in either. Sort where the order matters.

## Replace existing output

Take the first of these that the readers of the data allow:

1. An Iceberg table: `.sink_iceberg("sales.daily", mode="overwrite", catalog="...")`
   replaces the content.
2. A new path per run, such as `s3://b/daily/run=2026-01-31/`. Readers move to it after
   the job has succeeded, and a failed run harms nothing.
3. The same path: start the cluster, delete the old files, then sink. If the query fails
   after that, the output is incomplete until the next run, so tell the user.

In all three, the workers write the files. Don't `.collect()` the result to write it from
the client, also when it is small: that machine then needs access to the bucket.

## Sizing

Don't copy the executor settings. Run one partition, read memory and shuffle
volume in the profile, and choose the nodes from that. Start with fewer, larger
nodes when the job is mostly joins, and with more nodes when it mostly scans.

## What doesn't move

- Streaming jobs that never end: a Polars query is bounded. Run micro-batches on
  a schedule, or keep the streaming part where it is.
- A SQL endpoint for many concurrent dashboard users: write results to storage or
  a catalog and serve them from there.
- Scala, RDD code and Java UDFs: rewrite them as expressions. Python functions run
  with their packages on the workers, but an expression is much faster.

## Steps

1. Port the transformation. Put it in a function that takes and returns
   LazyFrames, so that it can be tested on small frames without a cluster.
2. Run old and new on the same partition. Compare row counts, sums per key and
   nulls.
3. Run one full partition on Nanook and size the job from its profile.
4. Schedule it (`references/production.md`), and run both jobs side by side until
   the numbers agree for a few days.

Docs: <https://docs.nanook.polars.io/migrate/spark/> and
<https://docs.polars.io/user-guide/migration/spark/>
