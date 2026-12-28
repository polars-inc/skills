# Profiling: find out why a query is slow, then fix it

Read the profile before you change the query. It shows which operation takes
the time, so that you change that one.

## Contents

Get a profile; read it with the tools; what to look for; share a profile.

## Get a profile

Remote queries always have one. For a query on this machine:

```python
pl.Config.enable_monitoring()                             # every query from here on
pl.Config.enable_monitoring(workspace="My workspace")     # in a specific workspace

with pl.Config(enable_monitoring=True):                   # only this block
    lf.collect()
```

Or without a change to the code:

```bash
POLARS_QUERY_MONITORING=1 POLARS_QUERY_MONITORING_WORKSPACE="My workspace" python job.py
```

- The query still runs here. Polars sends the plan and the statistics per
  operator to the workspace. The plan holds column names, file paths and the
  values in filters, and all members of the workspace can see it. Say so before
  you turn it on for sensitive queries.
- It needs `polars-nanook` and a login. Run `nanook login` first, or set the
  variables of a service account: without either, it opens a browser and waits.
- Monitored queries run on the streaming engine.
- `LazyFrame.profile()` no longer exists since Polars 2.0.

Without an account, `lf.explain()` shows the optimized plan and
`lf.show_graph(plan_stage="physical", raw_output=True)` the operations that can't
stream (`references/memory.md` in the `polars` skill reads it).

## Read it with the tools

With the Nanook MCP server connected: `list_workspaces`, then `list_queries` (the
newest is first), then one `analyse_query`. That is enough for most questions. For a
failed query it shows the error of every worker.

- **Is it the user's query?** With a `user` column, the list holds their own queries.
  Set `everyone` to true only when they ask about a colleague's query or the whole
  workspace. Without that column it can hold everyone's queries, without a name: compare
  the time and the files in the plan with what the user told you, and ask when they
  don't match.
- **No queries of their own?** Say so, and offer to look at everyone's.
- Workspaces can have the same name. When several match, ask which one.

Use `get_stage` for skew between workers or shuffle sizes, and
`get_query_plans` for the full plan. Without the tools, the *Queries* tab in the
portal shows the same.

Operator time is summed over threads and workers, so it can be larger than the
wall time. Compare operators with each other, not with the clock.

## What to look for

| In the profile | Meaning | Change |
|---|---|---|
| A scan reads all columns, or has no predicate | the filter can't reach the file | filter on a raw column, before joins |
| A scan has a predicate, and still reads all rows | a cast, a parse or `map_elements` around the column stops Polars from skipping row groups | compare the stored value in its own type: `pl.col("event_day") >= date(2026, 12, 1)` for a date, `>= "2026-12-01"` for text |
| A join with far more rows in than out | rows are thrown away after the expensive part | filter, select or aggregate both sides before the join. Use `how="semi"` if the other side only filters |
| Large shuffles before a join or group-by | the data moves between workers | send fewer columns and rows, aggregate first, use fewer and larger nodes, or `.single_node()` when it fits |
| A scan takes the time, and I/O is near 100% | reading is the limit | compute in the region of the data, more nodes, Parquet instead of CSV, partitioned files |
| Many bytes read for few rows out, with a predicate on the scan | the rows people ask for are spread over all files | write the table sorted or partitioned by the column they filter on |
| A stage takes seconds or minutes, and its operators milliseconds | the time went to waiting, not to the query | look at workers used and available, and at the attempt. Run it again before you rewrite anything |
| One worker finishes much later than the others | skew: a few keys hold most rows | treat those keys apart, filter out null keys, aggregate before the join |
| "In-memory fallback", or a stage on a single node | the operation can't stream or can't be distributed | replace the Python function with an expression, or add `is_elementwise=True` to `map_batches` when that is true |
| "Memory intensive" on a sort | sorting everything | drop the sort, or use `top_k` or `bottom_k` |
| Most of the time is planning | very many files or expressions | fewer, larger files. Expand over a selector instead of thousands of expressions |

Give the user the cause, the numbers behind it, and one rewrite. Run the new
version and compare the two profiles before you say how much faster it is.

## Share a profile

```python
result = lf.remote(ctx).sink_parquet("s3://bucket/out/").await_result()
print(result.share().url)                                  # valid for one week

pn.share_query("<query-id>", workspace="My workspace")     # any query from the portal
```

Anyone with the link can see that profile without an account, so create one only
when the user asks. `pn.list_shared_queries(...)` lists links and `.revoke()`
ends one.

Docs: <https://docs.nanook.polars.io/run/query-profile/>
