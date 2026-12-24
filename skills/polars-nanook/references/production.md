# A scheduled job from start to finish

## Contents

The job; login; schedule it; reruns; checks before going live; watch it.

## The job

```python
"""Daily revenue per country. Run: python job.py 2026-01-31"""

import sys
from datetime import date, timedelta

import polars as pl
import polars_nanook as pn

day = date.fromisoformat(sys.argv[1]) if len(sys.argv) > 1 else date.today() - timedelta(days=1)

pn.authenticate(interactive=False)          # service account, never waits for a browser

orders = pl.scan_parquet(f"s3://acme-lake/orders/dt={day}/*.parquet")
customers = pl.scan_parquet("s3://acme-lake/customers/*.parquet")

result = (
    orders.filter(pl.col("status") == "paid")
    .join(customers.select("customer_id", "country"), on="customer_id", how="left")
    .group_by("country")
    .agg(revenue=pl.col("amount").sum(), orders=pl.len())
)

ctx = pn.ComputeContext(
    workspace="acme",
    provider="serverless",
    region="eu-west-1",                     # the region of the buckets
    cpus=4,
    memory=16,
    cluster_size=2,                         # from a measured run
)
with ctx:                                   # stops the cluster, also after an error
    run = result.remote(ctx).sink_parquet(f"s3://acme-marts/revenue/dt={day}/").await_result()
    if run.status != pn.QueryStatus.SUCCESS:
        raise RuntimeError(f"the query ended as {run.status.name}")
```

Three things make it safe to run unattended: the login can't hang, the cluster
stops when the job fails, and the scheduler sees every failure. `await_result()`
raises for a failed query. The check on `status` catches one that was canceled, for
example because someone stopped the cluster.

## Login

Create a service account in the workspace settings, or with
`nanook service-account create --workspace-name "acme" --name "etl"`. The client
ID and secret are shown once. Store them in the secret store of the scheduler,
and pass them as `NANOOK_CLIENT_ID` and `NANOOK_CLIENT_SECRET`. The user does
this step: a secret doesn't belong in the chat or in the repository.

## Schedule it

The scheduler only submits the query and waits. The work happens on Nanook, so
the smallest runner is enough. Use what the team already has:

| Scheduler | How |
|---|---|
| Airflow, Dagster, Prefect | a task that runs the code above. Guides: `run/orchestration/airflow/`, `.../dagster/`, `.../prefect/` |
| AWS Lambda with EventBridge | submit and exit, for jobs that run longer than Lambda's 15 minutes. Guide: `run/orchestration/lambda/` |
| CI, such as GitHub Actions | a `schedule` trigger with the two secrets as environment variables |
| cron on a machine they have | `15 2 * * * python job.py` |

Guides are at `https://docs.nanook.polars.io/<path>`.

On Lambda, don't use `with ctx:`: the cluster would stop when the function
returns. Leave it to the idle timeout instead (on AWS, set `idle_timeout_mins=10`),
submit the sink without `await_result()`, and watch the result in the portal or with a second function.
Raise the function's timeout from the default of 3 seconds to a few minutes, so
that the cluster has time to start.
The packages are too large for a zip, so deploy a container image.

A GitHub Actions example:

```yaml
on:
  schedule:
    - cron: "15 2 * * *"        # UTC
  workflow_dispatch:
jobs:
  revenue:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.13" }
      - run: pip install polars polars-nanook
      - run: python job.py
        env:
          NANOOK_CLIENT_ID: ${{ secrets.NANOOK_CLIENT_ID }}
          NANOOK_CLIENT_SECRET: ${{ secrets.NANOOK_CLIENT_SECRET }}
```

## Reruns

Write every run to its own partition (`dt=<day>/`) and take the day as an
argument. Then a backfill is the same command with another date. A sink to a
directory doesn't remove the files of an earlier run: clear the partition first,
or write to an Iceberg table and delete the day before the append
(`references/catalogs.md`).

## Checks before going live

1. Run the query on one small partition with `.collect()` and compare the numbers
   with a source that the user trusts.
2. Run one full day remotely. Read the profile for memory and shuffle volume, and
   set `cpus`, `memory` and `cluster_size` from it.
3. Check that the workers can write to the target bucket, not only read.
4. Tell the user the size, the measured duration and the schedule, and ask for
   the go-ahead. A schedule keeps costing money, so it is their decision.

## Watch it

Label the queries (`result.remote(ctx).labels("daily-revenue")`), so that they are
easy to find in the *Queries* tab. A run that gets slower shows up there, and
`references/profiling.md` helps to explain it. Compute labels on the context
must exist in the workspace first.
