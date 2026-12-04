# Polars Nanook: Remote and Distributed Queries

Polars Nanook runs the same lazy Polars query on one large machine or
distributed over a cluster: `.collect()` becomes `.remote(ctx).collect()`,
with no other changes. The compute runs on serverless machines that Nanook
operates, on EC2 instances in the user's AWS account, or on a cluster the
user runs. Nanook also profiles queries that run locally with open-source
Polars, with no cluster involved. Nanook replaces the products formerly
called Polars Cloud (now the AWS deployment) and Polars On-Prem (now the
Helm chart, bare-metal and Ray deployments).

Use it when the user mentions Nanook, Polars Cloud, Polars On-Prem,
`polars_nanook`, `polars_cloud`, a `ComputeContext` or `ClusterContext`,
when a query outgrows one machine (`references/memory.md`), or when they
want to know why a query is slow or where its time and memory go. Everything in
SKILL.md still applies: build one lazy query, then execute it once.

## Contents

Install and authenticate; profiling local queries; reading profiles with
the MCP server; contexts; serverless; running a remote query; results;
distributed vs single node; data, packages and versions; catalogs; memory;
old names; docs map.

## Install and authenticate

```bash
pip install polars polars-nanook      # CLI: `nanook`
pip install 'polars-nanook[pyiceberg]'    # also needed for catalog names (see Catalogs)
```

`polars-nanook` pins the exact `polars` version it was built for, so do not
upgrade `polars` separately in that environment.

```python
import polars as pl
import polars_nanook as pn

pn.authenticate()                     # cached token, else browser login
pn.authenticate(interactive=False)    # CI: fail instead of opening a browser
```

Headless jobs use a service account: set `NANOOK_CLIENT_ID` and
`NANOOK_CLIENT_SECRET`, or `NANOOK_ACCESS_TOKEN`. A `ClusterContext` needs
no login.

## Profiling local queries

`pl.Config.enable_monitoring()` is the query profiler for open-source
Polars. The query still runs on the user's machine; Polars sends its plan
and per-operator metrics to a Nanook workspace, where they show up in the
*Queries* tab. Reach for it when a query is slow or uses too much memory.
`LazyFrame.profile()` was removed in Polars 2.0, so do not suggest it.

```python
import polars as pl

pl.Config.enable_monitoring()                             # every query from now on
pl.Config.enable_monitoring(workspace="My workspace")     # add organization= if the name is ambiguous

with pl.Config(enable_monitoring=True):                   # only inside the block
    lf.collect()

lf.collect(engine=pl.StreamingEngine(monitoring=True))    # one query
```

Or turn it on without changing the code:

```bash
POLARS_QUERY_MONITORING=1 POLARS_QUERY_MONITORING_WORKSPACE="My workspace" python job.py
```

What the profile shows for each query:

- a timeline with planning time and run time;
- the optimized logical plan;
- the physical plan, with rows, morsels, CPU time and I/O time per
  operator, updated while the query runs;
- flags on operators: "Memory intensive", and "In-memory fallback" for
  operations the streaming engine cannot run (`references/memory.md`).

Requirements and side effects:

- A Nanook account, and `polars-nanook` installed in the same environment.
  Without the package, enabling monitoring raises an error asking to
  install it.
- `polars-nanook` pins one exact `polars` version, so installing it can
  change the installed Polars. Monitoring works only on that pairing.
- The first monitored query logs in through the browser. Log in first
  with `nanook login`, or with `pn.authenticate(interactive=False)` plus
  service-account variables in CI (see above).
- Monitoring switches queries to the streaming engine, because only that
  engine collects per-operator metrics. Turning it off does not switch
  back; a `with pl.Config(enable_monitoring=True):` block does.
- Everyone in the workspace can see the profiles. The plan includes column
  names, file paths and literal values from filters, so check with the
  user before monitoring sensitive queries.

## Reading profiles with the MCP server

The Nanook MCP server lets an agent read the profiles of local and remote
queries itself. When its tools are available (named `nanook`), use them
instead of sending the user to the portal:

| Tool | Use |
|---|---|
| `list_workspaces`, `list_queries` | find the query, newest first |
| `analyse_query` | start here: timeline, stages, hottest operators, I/O |
| `get_stage` | one stage: per-worker timings (skew), shuffle sizes, physical plan |
| `get_query_plans` | logical plan and a summary of the stages |
| `start_compute`, `stop_compute` | start or stop compute in a workspace connected to AWS |

- `start_compute` starts EC2 instances that the user pays for until they
  stop, and `stop_compute` fails the queries still running on the
  cluster. Ask before calling either.
- Without the tools, suggest that the user adds the server; do not change
  their MCP configuration yourself. In Claude Code:

  ```bash
  claude mcp add --transport http nanook https://mcp.nanook.pola.rs/mcp
  ```

  Then sign in with `/mcp` and select `nanook`. The server acts as the user
  and sees their workspaces. Other clients: docs path `get-started/mcp`.

## Contexts

A context says where remote queries run.

```python
# serverless: Nanook runs the machines (see Serverless)
ctx = pn.ComputeContext(workspace="My workspace", provider="serverless", cpus=4, memory=16)

# AWS: Nanook starts EC2 instances in the workspace's AWS account
ctx = pn.ComputeContext(workspace="My workspace", provider="aws", cpus=8, memory=32, cluster_size=4)
ctx = pn.ComputeContext(workspace="My workspace", provider="aws", instance_type="m7i.xlarge")

# a cluster you run (Helm chart, bare-metal): connect to its scheduler
ctx = pn.ClusterContext(uri="https://scheduler.internal")
# Ray: RayComputeContext from the polars_nanook_ray package
```

- `ComputeContext` arguments are keyword-only. `memory` and `storage` are
  GB, and `cpus`/`memory` are lower bounds. `cluster_size` defaults to 1.
- Without `provider`, `NANOOK_DEFAULT_PROVIDER` applies, then the
  workspace's default provider. A workspace without an AWS account
  connected defaults to serverless.
- On AWS, a context with no size uses the workspace defaults. Serverless
  has no defaults: set `cpus` and `memory`.
- AWS compute runs on ARM64 unless `instance_type` names another
  architecture.
- The cluster starts on the first query (about a minute on AWS; about a
  second on serverless, 20 seconds from cold) and keeps running until
  `idle_timeout_mins` without queries. Unset, it uses the workspace's
  idle timeout for that provider; the minimum is 10.
- Stop it when done:
  - `with pn.ComputeContext(...) as ctx:` makes `ctx` the default inside
    the block and stops the cluster on exit.
  - `ctx.stop()` stops it explicitly.
  - `ctx.start(wait=True)` starts it ahead of the first query.
- `pn.set_compute_context(ctx)` sets a default, after which
  `lf.remote().collect()` needs no argument. It also works as a `with`
  block or a decorator.
- `ctx.cluster_info()` shows the cluster's versions, where results without
  a sink go, whether local paths are allowed, and how many workers a query
  can use.

## Serverless

Serverless (beta) is on for every workspace and needs no deployment.

```python
ctx = pn.ComputeContext(
    workspace="My workspace",
    provider="serverless",
    region="us-east-2",          # default: the workspace's region
    cpus=4,
    memory=16,
    cluster_size=2,
)
with ctx:
    df = query.remote(ctx).collect()
```

- Regions: `us-east-1`, `us-east-2`, `eu-central-1`, `eu-north-1`,
  `eu-west-1`, `ap-southeast-2`. Use the region of the data.
- Nodes are ARM64 with at least 2 CPUs and 4 GB. `storage` and
  `instance_type` are not supported, and there is no autoscaling, GPU or
  HDFS.
- Only the latest `polars` and `polars-nanook` releases are supported, so
  upgrade both before blaming the query.
- The workers read and write S3 in their own region only: no HTTP URLs,
  GCS or Azure. Each bucket needs the bucket policy shown in the portal
  under *Integrations > Infrastructure > Serverless*. Keep its condition
  on the workspace ID. A bucket with its own KMS key also needs
  `kms:Decrypt` and `kms:GenerateDataKey` for the same role.
- The data a query processes runs through Polars' AWS account. Check with
  the user before running sensitive data on serverless.
- Billing is per vCPU-hour and GB-hour of memory, scheduler included,
  from start until stop. Scope the context with `with` or call
  `ctx.stop()`.

## Running a remote query

```python
lineitem = pl.scan_parquet("s3://bucket/lineitem/")    # storage the workers can read

query = (
    lineitem.filter(pl.col("l_shipdate") > pl.date(1995, 3, 15))
    .group_by("l_returnflag")
    .agg(pl.col("l_extendedprice").sum())
)

df = query.remote(ctx).collect()                       # small result -> DataFrame

query.remote(ctx).sink_parquet("s3://bucket/out/").await_result()   # large result
```

`pl.sql(...)` and `SQLContext.execute(...)` return LazyFrames, so
`.remote(ctx)` works on SQL the same way.

`lf.remote(ctx, ...)` takes:

- `engine`: `"auto"`, `"streaming"`, `"in-memory"` or `"gpu"`.
- `n_retries`: retries for failed tasks.
- `priority`.

## Results

- `.collect()` gathers the whole result on one worker and sends it to the
  client. Use it only for results that fit in memory.
- Sink large results: `.sink_parquet`, `.sink_csv`, `.sink_ipc`,
  `.sink_iceberg` and `.sink_delta` write from the workers.
  - A sink returns as soon as the query is submitted;
    `.await_result()` waits and raises if the query failed.
  - A path without an extension (`s3://bucket/out/`) is a directory where
    every worker writes its own files.
  - A single file (`out.parquet`) needs `sink_to_single_file=True` and is
    written by one worker. Without the flag, the sink raises `ValueError`.
  - `.sink_delta` commits all files as one Delta version. On a Helm chart
    or bare-metal cluster, the workers need `deltalake` installed and
    `worker.extras.deltalake.enabled` set.
- `.show()`, `.execute()` and `.await_and_scan()` keep the result in the
  cluster's results location. On serverless and AWS it is set up
  automatically and kept for one day. On a cluster you run, they need an
  "anonymous results" location configured.
- `.remote(ctx).explain()` and `.show_graph()` show the distributed plan
  without running it.

## Distributed vs single node

Remote queries run on the distributed engine by default: stages connected
by shuffles, spread over the workers.

```python
query.remote(ctx).single_node().collect()                       # one worker
query.remote(ctx).distributed(min_workers=2, max_workers=8).sink_parquet(...)
```

- `NANOOK_SINGLE_NODE=1` or `pn.Config.set_single_node()` forces single
  node globally.
- `.distributed()` tunes the run with `partitions_per_worker`,
  `equi_join_broadcast_limit` and
  `single_worker_ops="auto"|"allow"|"forbid"`.

Some parts of a distributed query run on a single worker:

- `map_batches` without `is_elementwise=True`
- data created in the client (`pl.LazyFrame({...})`, `df.lazy()`)
- a single CSV or NDJSON file. A large Parquet file is split across workers
  by row group.

Prefer native expressions and Parquet. The query profile marks
single-node stages, and marks operations that fell back to the in-memory
engine.

## Data, packages and versions

- **Scans and sinks run on the workers.** Paths must be object storage
  (`s3://`, `gs://`, `az://`, ...) or a filesystem shared by every worker.
  A local path fails with `InvalidOperationError: 'file://' uri not
  supported as scan`: upload the data to object storage first.
  - On serverless, only S3 in the cluster's region (see Serverless).
  - On AWS, the workers read S3 through their IAM role.
  - For other storage, pass `storage_options` or a `credential_provider`.
- **Python UDFs and plugins** need their packages on the workers as well as
  the client. On serverless and AWS, pass `requirements="requirements.txt"`
  to `ComputeContext`; on a cluster you run, install them in the worker
  image. Serverless and default AWS workers are ARM64, so compiled
  packages need ARM64 wheels.
- **Versions must match.** For a `ClusterContext`, the client's `polars`
  must match the cluster's release, and Python must match to the patch
  version because UDFs are pickled. Mismatches show up as
  "deserialization failed" errors.

## Catalogs

A workspace can connect AWS Glue and S3 Tables Iceberg catalogs on the
portal's *Catalogs* page. Queries then refer to a catalog by name, and
Nanook gives the clusters and the workspace's members short-lived
credentials for it, so no AWS keys go in `storage_options`.

```python
orders = pl.scan_iceberg("sales.orders", catalog="lakehouse")
orders.remote(ctx).collect()

query.remote(ctx).sink_iceberg("sales.daily", mode="append", catalog="lakehouse").await_result()
```

For a query that runs on the user's machine, install the resolver once per
Python process:

```python
pn.CatalogResolver("My workspace").install()
pl.scan_iceberg("sales.orders", catalog="lakehouse").collect()
```

- The client needs `pip install 'polars-nanook[pyiceberg]'`, also for
  remote queries: `pl.scan_iceberg` raises
  `ModuleNotFoundError: No module named 'pyiceberg'` without it.
- Without the resolver, a local query looks the name up in PyIceberg's own
  configuration (`~/.pyiceberg.yaml`, `PYICEBERG_*` variables), which can
  point at a different catalog or none.
- One process resolves catalogs of one workspace. If a catalog is moved,
  restart the Python session.
- Polars marks catalog names in `scan_iceberg` as unstable.

## Memory

Each worker spills to disk like local Polars (`references/memory.md`).

- **Serverless:** size nodes with `memory=`.
- **AWS:** size machines with `memory=` or `instance_type=`. For heavy
  spills and shuffles, pick an instance type with local NVMe storage (for
  example `m8id.*`); otherwise spills go to a slow gp3 volume.
- **Helm chart:** `resources.limits.memory`.
- **Bare-metal:** `memory_limit` in bytes, as a plain integer. It needs a
  delegated cgroup, otherwise you get "failed to enforce memory limits".
- **Ray:** `worker_overrides={"memory_limit": BYTES}`.

Spilling starts at 80% of the limit. A task near the limit is aborted, and
the failed stage is rescheduled. On a query that runs out of memory, try
these in order:

1. `.distributed(partitions_per_worker=4)`
2. More workers
3. Bigger workers, sized from the per-stage worker memory in the profile of
   a run on a smaller sample.

## Old names

Old code may use these names. They still work for now; write the new ones.

| Old | New |
|---|---|
| `pip install polars-cloud` | `pip install polars-nanook` |
| `import polars_cloud as pc` | `import polars_nanook as pn` |
| `pc` CLI | `nanook` CLI |
| `POLARS_CLOUD_CLIENT_ID` etc. | `NANOOK_CLIENT_ID` etc. |
| `polars_cloud_ray.RayClusterContext(config)` | `polars_nanook_ray.RayComputeContext(...)` (no compatibility layer) |

Polars' own storage variables, such as `POLARS_CLOUD_MAX_RETRIES`, keep
their names.

## Docs map

Fetch `https://docs.nanook.pola.rs/<path>/` when you need more than this
file:

| Need | Path |
|---|---|
| Quickstart, local profiling | `get-started` |
| Reading a query profile | `run/query-profile` |
| MCP server for AI assistants | `get-started/mcp` |
| Choose serverless / AWS / Helm / bare-metal / Ray | `get-started/choose-a-deployment` |
| Serverless: first query, regions, bucket policy | `get-started/serverless`, `deploy/serverless` |
| Login, service accounts | `run/authenticate` |
| `ComputeContext` / `ClusterContext` | `run/compute-context`, `run/cluster-context` |
| `.remote()`, sinks, stored results | `run/remote-query`, `run/stored-results` |
| Cloud storage credentials | `run/storage` |
| Python packages on workers | `run/packages` |
| Distributed engine, scaling, workers | `run/distributed-engine`, `run/scale-out` |
| Worker memory limits | `deploy/configure/workers` |
| Error messages | `reference/errors` |
| Cluster releases and pinned Polars versions | `releases` |

Catalogs are not in the docs yet; the client's release notes are at
`https://github.com/pola-rs/polars-nanook-client/releases`.
