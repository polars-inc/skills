# Out of memory

`collect()` streams data in batches and spills to disk when memory runs low, so a query can be
larger than RAM. If one fails anyway, find the cause below. Don't rewrite it as eager code or as
a loop over chunks: that uses more memory.

## Contents

Find the cause; operations that load everything; set a limit; on a cluster.

## Find the cause

1. **A huge result?** The output of `collect()` must fit in memory. Write it with a sink instead:
   `lf.sink_parquet("out.parquet")`, or `sink_csv`, `sink_ipc`, `sink_ndjson`.
2. **Eager code?** `read_*` loads whole files. Use `scan_*` and one lazy query, without
   `engine="in-memory"`, which never spills.
3. **Too much data in?** Filter and select in the scan, and drop a sort that the result doesn't
   need. This helps more than any setting.
4. **An operation that loads everything?** See the next section.
5. **Memory outside Polars?** Python objects, NumPy arrays and other libraries aren't counted.
   Give Polars a lower limit, as below.
6. **`exceeded the out-of-core disk budget`?** Raise `POLARS_OOC_DISK_BUDGET_MB`, or point
   `POLARS_OOC_SPILL_DIR` at a larger disk.
7. **Is this machine too small?** Run the same query on Polars Nanook with `.remote(ctx)` (skill
   `polars-nanook`).

## Operations that load everything

| Operation | Instead |
|---|---|
| `map_batches` | an expression, or `is_elementwise=True` when the function works row by row (`streamable=True` on a LazyFrame) |
| `median`, `quantile`, `rank` | `approx_quantile(0.5)` when an approximate value is enough |
| `agg(pl.col("v"))`, `implode()`, `head()`, `top_k()`, `map_groups()` in a group-by | an aggregate such as `min()`, `max()` or `sum()` |
| `first()` or `last()` in a group-by | `min_by()` or `max_by()` on the column that gives the order |
| `unique(subset=...)`, `unique(maintain_order=True)` | `unique()` over only the columns you need |
| `over()` with `mapping_strategy="join"` or `"explode"` | a group-by |
| `join(validate=...)` | check the keys in a separate query |
| `join_asof(by=...)` | the same, with both sides sorted on `by` with `.sort()` |

Find them in the plan of your query:

```python
dot = lf.show_graph(engine="streaming", plan_stage="physical", raw_output=True)
print([n for n in ("in-memory-map", "in-memory-join", "columnar-function") if n in dot])
```

## Set a limit

By default, Polars starts to spill at 80% of the memory of the machine or container. Set the
limit before the import, or call `pl.Config.reload_env_vars()` afterwards:

```python
import os
os.environ["POLARS_OOC_MEMORY_BUDGET_MB"] = "8000"
import polars as pl
```

Run with `POLARS_VERBOSE=1` to check how much memory Polars detected. The process can use
more memory than the spill budget. To stay under a fixed limit, start with half of it and
measure the peak.

Set `POLARS_OOMKILL_THRESHOLD_MB` or `POLARS_OOMKILL_THRESHOLD_FRACTION` above the spill
budget to stop the process if Polars memory exceeds the threshold. On Linux, a cgroup
limit such as systemd's `MemoryMax=` can cap total job memory.

| Variable | Default | What it sets |
|---|---|---|
| `POLARS_OOC_MEMORY_BUDGET_MB` | none | the memory where spilling starts |
| `POLARS_OOC_MEMORY_BUDGET_FRACTION` | `0.8` | the same, as a share of total memory |
| `POLARS_OOC_SPILL_DIR` | `/var/tmp/polars-$USER/spill` on Linux | where spill files go: a fast local disk |
| `POLARS_OOC_DISK_BUDGET_MB` | `64000` | the most that a query may spill |
| `POLARS_OOC_LOG_METRICS` | off | `1` prints what was spilled |

## On a cluster

Workers on Polars Nanook spill the same way. `compute.md` in the `polars-nanook` skill says what
to change when they run out of memory.
