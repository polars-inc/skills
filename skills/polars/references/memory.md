# Memory Limits and Out-of-Core Processing

`collect()` runs on the streaming engine, which processes data in batches
and spills to disk when it nears its memory budget, so a query can be larger than
RAM. When one fails anyway, find out why with the checklist below rather than
rewriting the query as eager code or manual chunk loops: eager code uses more
memory, not less.

## Contents

The memory budget; configuring it; operations that cannot stream;
diagnosing out-of-memory; on a cluster.

## The memory budget

- The budget is `POLARS_OOC_MEMORY_BUDGET_FRACTION` (default `0.8`) times
  total memory, capped by `POLARS_OOC_MEMORY_BUDGET_MB` if set. MB means
  1,000,000 bytes.
- Total memory is the smallest of system RAM and any cgroup limit, so a
  container's limit is respected.
- Above the budget, sorts, group-bys, equi-joins (including semi and anti
  joins), `over()` windows, `unique()` and the final `collect()` buffer
  spill to disk and read back when needed. Results are identical, only
  slower.
- **Three of them don't spill in 2.2:** `unique(subset=...)`,
  `unique(maintain_order=True)`, and a group-by that uses `first()` or `last()`. For
  data larger than memory, use `min()`, `max()` or `sum()` in the group-by, or
  `unique()` over only the columns you need.
- The budget counts only memory Polars allocates. Python objects, NumPy
  arrays and other libraries in the same process take from the remaining
  20%.
- **The budget is where spilling starts, not a hard cap.** The process uses
  more than the budget: the interpreter, buffers in flight and the result
  all sit on top of it. To keep a process under a fixed limit, start with a budget
  of half that limit and measure the peak. For a hard limit on the whole process,
  run it in a cgroup with `MemoryMax` (the kernel kills it, and Polars reads the
  cgroup limit as total memory). `POLARS_OOMKILL_THRESHOLD_MB` aborts the process
  too, but counts only what Polars itself allocates.
- `engine="in-memory"` never spills. Do not pass it for large data.

## Configuring it

All these are environment variables **read when `polars` is imported**.
Setting `os.environ` after `import polars` has no effect until you call
`pl.Config.reload_env_vars()`. The spill directory can't change after the first
spill. Set them in the shell, the container spec,
or at the top of the entry script before the import:

```python
import os
os.environ["POLARS_OOC_MEMORY_BUDGET_MB"] = "8000"    # before importing polars
import polars as pl

# already imported (a notebook, a library): set, then reload
os.environ["POLARS_OOC_MEMORY_BUDGET_MB"] = "8000"
pl.Config.reload_env_vars()
```

| Variable | Default | Purpose |
|---|---|---|
| `POLARS_OOC_MEMORY_BUDGET_FRACTION` | `0.8` | Fraction of total memory Polars may use before spilling |
| `POLARS_OOC_MEMORY_BUDGET_MB` | unlimited | Absolute cap; the budget is the smaller of the two |
| `POLARS_OOC_SPILL_DIR` | `/var/tmp/polars-$USER/spill` (Linux), temp dir elsewhere | Where spill files go; use a fast local disk, not tmpfs |
| `POLARS_OOC_DISK_BUDGET_MB` | `64000` | Max spilled data before the query aborts |
| `POLARS_OOC_SPILL_COMPRESSION_LEVEL` | `1` | zstd level for spill files; `0` disables compression |
| `POLARS_OOC_LOG_METRICS` | off | `1` prints spill stats per operator; `written=0` means that nothing spilled |
| `POLARS_OOMKILL_THRESHOLD_MB` / `_FRACTION` | off | Polars aborts the process (exit code 134) when its own allocations exceed it |

Spill files are deleted when the query no longer needs them.

## Operations that cannot stream

Some operations load their whole input into memory and run it on the
in-memory engine. A fallback is the usual reason a streaming query runs
out of memory. Common ones:

- `Expr.map_batches`. Pass `is_elementwise=True` when the function works row by row,
  and it streams. For `LazyFrame.map_batches` that is `streamable=True`.
- `median`, `quantile`, `rank`. `approx_quantile(0.5)` is an approximate median that
  streams.
- in a group-by, everything that collects rows: `agg(pl.col("v"))`, `implode()`,
  `head()`, `top_k()` and `map_groups()`
- `over()` with `mapping_strategy="join"` or `"explode"`
- joins with `validate=`
- `join_asof(by=...)`, unless both sides are sorted on `by` with `.sort()` or
  `.set_sorted()`
- `unique(keep="last", maintain_order=True)`

Find fallbacks in the physical plan. The nodes `in-memory-map`,
`in-memory-join` and `columnar-function` mark them:

```python
dot = lf.show_graph(engine="streaming", plan_stage="physical", raw_output=True)
print([n for n in ("in-memory-map", "in-memory-join", "columnar-function") if n in dot])
```

`lf.explain()` shows the logical plan only; it does not reveal fallbacks.
Fix a fallback by filtering and selecting before it, so less data reaches
it, or by replacing a UDF with a native expression.

## Diagnosing out-of-memory

Work through these in order:

1. **Collecting a huge result?** The output of `collect()` must fit in RAM.
   Write large outputs with `lf.sink_parquet(...)` (or `sink_csv`,
   `sink_ipc`, `sink_ndjson`) instead.
2. **Eager code or `engine="in-memory"`?** Make it one lazy query on the
   default engine (SKILL.md "Default stance"). `read_*` loads whole files,
   so use `scan_*`.
3. **Fallback in the plan?** Check with `show_graph` as above. A Nanook
   profile (`pl.Config.enable_monitoring()`, skill `polars-nanook`) marks
   "In-memory fallback" and "Memory intensive" operators on the real run.
4. **Is the detected limit right?** Run with `POLARS_VERBOSE=1` and check
   the `total memory:` line against the machine or container limit.
5. **Is it spilling?** Run with `POLARS_OOC_LOG_METRICS=1` and look at `written=`. If
   it stays 0 while memory runs out, the query uses an operation that can't spill or
   stream (see above), or the memory is outside the budget: Python objects, other
   libraries, or other processes. For the last case, lower
   `POLARS_OOC_MEMORY_BUDGET_FRACTION` or set `POLARS_OOC_MEMORY_BUDGET_MB`
   to leave headroom.
6. **`ComputeError: ... exceeded the out-of-core disk budget`?** Raise
   `POLARS_OOC_DISK_BUDGET_MB` or point `POLARS_OOC_SPILL_DIR` at a larger
   disk.
7. **Short of memory or disk on this machine?** Run the same query on Polars
   Nanook with `.remote(ctx)` (skill `polars-nanook`), on one large node or on
   several.

Filtering early and selecting only the needed columns, ideally in the scan,
reduces memory more than any setting.

## On a cluster

Nanook workers spill the same way. Set the memory per worker with the
deployment's memory limit, and fix out-of-memory with more partitions or
workers. The section "Memory" in `compute.md` of the `polars-nanook` skill has the
order to try them in.
