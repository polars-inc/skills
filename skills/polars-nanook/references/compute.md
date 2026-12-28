# Compute: contexts, storage, packages, versions, memory

A context says where remote queries run. The query itself doesn't change.

## Contents

Contexts; serverless; AWS; a cluster they run; starting, reusing and stopping;
running a remote query; distributed or single node; storage access; packages
and versions; memory; old names; docs map.

## Contexts

```python
# serverless: Polars Nanook runs the machines
ctx = pn.ComputeContext(workspace="My workspace", provider="serverless",
                        region="eu-west-1", cpus=4, memory=16, cluster_size=2)

# AWS: EC2 instances in the AWS account connected to the workspace
ctx = pn.ComputeContext(workspace="My workspace", provider="aws", cpus=8, memory=32, cluster_size=4)
ctx = pn.ComputeContext(workspace="My workspace", provider="aws", instance_type="m7i.xlarge")

# a cluster they run (Helm chart, bare-metal): connect to its scheduler, no login needed
ctx = pn.ClusterContext(uri="https://scheduler.internal")
# Ray: RayComputeContext from the polars_nanook_ray package
```

- Arguments are keyword-only. `cpus` and `memory` (GB) are per node.
  `cluster_size` is the number of nodes. Always pass it: on AWS a missing value
  comes from the workspace defaults and can be larger than you announced. On
  serverless it is 1.
- Without `provider`, `NANOOK_DEFAULT_PROVIDER` applies, then the workspace's
  default. Pass it in scripts, so that they do the same everywhere.
- `pn.set_compute_context(ctx)` sets a default, after which `lf.remote()` needs
  no argument.

## Serverless

- On by default for every workspace. Starts in about a second from warm
  machines, in some 15 seconds from cold.
- Use the region of the data. The portal lists the available regions, and
  without `region` the workspace's default applies.
- Nodes are ARM64 with at least 2 CPUs and 4 GB. Always set `cpus` and `memory`
  together. Without them the client raises, or, in newer versions, connects to
  the user's default cluster. `run_sql_query` uses that cluster too, so `with` or
  `stop()` would end those queries.
- `instance_type`, `storage`, GPUs, autoscaling and HDFS are for the other
  deployments.
- Only the latest `polars` and `polars-nanook` releases are supported. Upgrade
  both before looking for another cause of an error.
- The workers reach S3 in their own region only. HTTP URLs, Google Cloud
  Storage and Azure don't work.
- **Bucket access:** an admin adds the policy from *Integrations >
  Infrastructure > Serverless* to the bucket. It names the role of Polars
  Nanook, and its condition on the workspace ID must stay: without it, every
  workspace could use the bucket. Without `s3:PutObject` the bucket is
  read-only. A bucket with its own KMS key also needs `kms:Decrypt` and
  `kms:GenerateDataKey` for the same role.
- The query data passes through Polars' AWS account. Shuffle data is deleted
  when the query no longer needs it, and stored results after at most a day.
  Mention this when the data is sensitive.
- Billed per vCPU-hour and GiB-hour of memory, from start to stop.

## AWS

- The workspace is connected to an AWS account once, with a CloudFormation
  stack (`get-started/aws` in the docs).
- `cpus` and `memory` are lower bounds, and Nanook picks the cheapest current
  instance type that meets both. Name an `instance_type` when production needs
  specific hardware. For heavy shuffles and spills, pick one with local NVMe
  storage, such as `m8id.*`.
- A cluster takes longer to start than on serverless.
- For compute that must not accept inbound connections, use
  `connection_mode="proxy"`. `.collect()` doesn't work in that mode, so sink.

## Starting, reusing and stopping

- The cluster starts on the first query. `ctx.start(wait=True)` starts it ahead.
- `with ctx:` stops it when the block ends, also after an error. `ctx.stop()`
  stops it by hand. Otherwise it stops after `idle_timeout_mins` without queries.
  The minimum is 10. Without a value the setting of the workspace applies: on AWS
  60 unless an admin changed it, and on serverless a shorter one.
- `ctx.register("etl-small")` saves the settings as a manifest.
  `pn.ComputeContext(workspace=..., name="etl-small")` starts it or reconnects
  to the running cluster, so several scripts can share one. Don't use `with` or
  `stop()` on such a shared cluster: it ends every query that still runs on it.
  Their Polars and Python versions must match the ones in the manifest.
- `pn.ComputeContext.list("My workspace")` shows every cluster with its status.
  Use it, or `nanook compute list`, to check that nothing was left running.
  `pn.ComputeContext.connect(id)` reconnects to one.

## Running a remote query

```python
q.remote(ctx).collect()                                       # small result to this machine
q.remote(ctx).show()                                          # first 10 rows
q.remote(ctx).sink_parquet("s3://bucket/out/").await_result() # large result, written by the workers
res = q.remote(ctx).execute(blocking=False)                   # submit now, res.await_result() later
```

- `sink_parquet`, `sink_csv`, `sink_ipc`, `sink_iceberg` and `sink_delta` write
  from the workers. A path that ends in `/` is a directory where every worker
  writes its own files. One file needs `sink_to_single_file=True` and is written
  by one worker.
- `.collect()` gathers the whole result on one worker and sends it to the
  client. Use it for results that fit in memory.
- `.execute()`, `.show()` and `.await_and_scan()` keep the result with the
  cluster, for a day on serverless and AWS.
- `.remote(ctx).explain()` and `.show_graph()` show the distributed plan without
  reading data. The cluster makes the plan, so the call starts one if none runs.

## Distributed or single node

Remote queries run on the distributed engine: stages, connected by shuffles,
spread over the workers.

```python
q.remote(ctx).distributed(max_workers=8, partitions_per_worker=4).sink_parquet(...)
q.remote(ctx).single_node().collect()
```

- Scan-heavy queries like many nodes, because each adds read bandwidth.
  Join-heavy queries that fit on one large node are often faster with
  `.single_node()`, which has no shuffles.
- These run on a single worker: `map_batches` without `is_elementwise=True`, data
  that the client created (`pl.LazyFrame({...})`), and each CSV or NDJSON file.
  Store large inputs as Parquet or as many files.
- A worker runs one query at a time. Queries that are submitted together run side
  by side only when their `max_workers` leaves workers free.

## Storage access

Scans and sinks run on the workers, with the credentials of the workers.
They can't read a path on the client: upload the file to object storage, or run
that part locally.

| Deployment | Access to data |
|---|---|
| Serverless | the bucket policy, S3 in the same region |
| AWS | the worker role of the CloudFormation stack |
| A cluster they run | workload identity, the machine's credentials, or `storage_options` per scan |

`credential_provider=pl.CredentialProviderAWS(assume_role={...})` on a scan or a
sink uses another IAM role. Don't put access keys in the code.

## Packages and versions

- Expression plugins (GeoPolars included) and Python functions need their
  package on the workers. Pass `requirements="requirements.txt"` to
  `ComputeContext`. On a cluster they run, install it in the worker image.
  Serverless and default AWS nodes are ARM64, so a compiled package needs an
  ARM64 wheel.
- `polars-nanook` pins one `polars` version. Upgrade the two together.
- With a `ClusterContext`, the client's Polars must match the cluster's release,
  and Python must match to the patch version. That also holds without Python
  functions of your own, because scans of cloud storage carry a Python credential
  provider. A mismatch shows up as "deserialization failed".

## Memory

Workers spill to disk like local Polars does. When a worker runs out of memory,
try in this order:

1. `.distributed(partitions_per_worker=4)`: smaller tasks, lower peak.
2. More nodes.
3. More memory per node, sized from the worker memory in the profile of a
   smaller run.

On a cluster they run, the limit is `resources.limits.memory` (Helm),
`memory_limit` in bytes (bare-metal) or `worker_overrides` (Ray).

## Old names

Polars Cloud and Polars On-Prem are now Polars Nanook. Write the new names. The old
environment variables still work, but the old import and `pc` command only while the
old `polars-cloud` package is installed.

| Old | New |
|---|---|
| `pip install polars-cloud` | `pip install polars-nanook` |
| `import polars_cloud as pc` | `import polars_nanook as pn` |
| `pc` command | `nanook` command |
| `POLARS_CLOUD_CLIENT_ID` and others | `NANOOK_CLIENT_ID` and others |
| `polars_cloud_ray.RayClusterContext(config)` | `polars_nanook_ray.RayComputeContext(...)`, not compatible |

Polars' own storage variables, such as `POLARS_CLOUD_MAX_RETRIES`, keep their
names.

## Docs map

`https://docs.nanook.polars.io/<path>/`, or `https://docs.nanook.polars.io/llms.txt`
for the full list:

| Need | Path |
|---|---|
| Compare the deployments, and what leaves the user's infrastructure | `get-started/choose-a-deployment` |
| Serverless setup, regions, bucket policy | `deploy/serverless` |
| Compute contexts, cluster contexts | `run/compute-context`, `run/cluster-context` |
| Results | `run/remote-query`, `run/stored-results` |
| Storage credentials | `run/storage` |
| Packages on workers | `run/packages` |
| Scaling, distributed engine | `run/scale-out`, `run/distributed-engine` |
| Kubernetes, bare-metal, Ray, air-gapped | `deploy/kubernetes`, `deploy/bare-metal`, `deploy/ray`, `deploy/air-gapped` |
| Error messages | `reference/errors` |
| Public test data (10 GB to 1 TB) | `reference/public-datasets` |
