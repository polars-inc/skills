# Iceberg catalogs

With a catalog in the workspace, people and jobs name a table
(`sales.orders`) instead of a path, and Polars Nanook hands out short-lived
credentials. Nobody needs AWS keys, and CloudTrail shows which user (for a local
query) or which cluster (for a remote one) used the role.

## Contents

Connect a catalog; find tables and columns; query it remotely; query it from a
laptop; SQL on a catalog; write; a catalog managed by Polars; problems.

## Connect a catalog

A workspace admin does this once, on the *Catalogs* page of the workspace:

1. *Add catalog*, choose AWS Glue or S3 Tables, and give it a name. Queries pass
   that name as `catalog=`.
2. Enter the region and AWS account (Glue) or the table bucket ARN (S3 Tables).
3. Create the role that the page describes, with CloudFormation or by hand in
   IAM. It decides what the catalog's users can read and write. For read-only
   use, leave the write actions out of its policy.
4. *Check connection*, or *Save and test* for a role made by hand. If the test fails, the page names what to fix.

Every member of the workspace can then use the catalog, as far as its role
allows.

With the Nanook tools you can do step 2 for an admin who asks for it. `add_catalog`
takes a name (lowercase letters, digits, `-` and `_`) with `region` and `account_id`
for Glue, or with `table_bucket_arn` for S3 Tables. It makes no calls to AWS. It
returns the trust policy and the permissions policy of the role, which can read and
write. Creating the role changes the user's AWS account, so give them the policies
and the steps instead of doing it. They finish on the *Catalogs* page: enter the ARN
of the role and test the connection.

## Find tables and columns

`list_catalogs` shows every catalog with its status, and `get_catalog` goes down from
there: the catalog alone gives its namespaces, with `namespace` the Iceberg tables in
it, with `table` the columns. Long lists come in pages: pass `next_token`.

| Status | Meaning |
|---|---|
| `Connected` | clusters can read it |
| `NotTested` | saved, but nobody tested the connection. An admin does that on the *Catalogs* page |
| `NeedsAccess` | the test failed, and `failure_kind` says why, such as `LakeFormation` (grant the role access to the databases) or `Kms` (allow the role to decrypt) |

Without these tools, `pl.scan_iceberg("sales.orders", catalog="lakehouse").collect_schema()`
shows the columns of a table that you know.

## Query it remotely

```python
orders = pl.scan_iceberg("sales.orders", catalog="lakehouse")
with ctx:
    orders.filter(pl.col("day") >= pl.date(2026, 1, 1)).remote(ctx).collect()
```

The query carries only the name. The cluster resolves it with the role of the
catalog.

## Query it from a laptop

```bash
pip install 'polars-nanook[pyiceberg]' 'polars[iceberg,pyarrow]'
nanook login
```

```python
import polars as pl
import polars_nanook as pn

pn.CatalogResolver("My workspace").install()       # once per Python process
pl.scan_iceberg("sales.orders", catalog="lakehouse").head(100).collect()
```

The same line works remotely with `.remote(ctx)`, so people explore on their
machine and send the big query to Nanook. The client needs these extras for
remote queries too.

Without the resolver, a local query looks the name up in PyIceberg's own
configuration, which can point somewhere else or nowhere. One process resolves
the catalogs of one workspace.

## SQL on a catalog

For a question with a small answer, `run_sql_query` of the Nanook tools reads every
connected catalog as `catalog.namespace.table`. The skill file has the steps. In code
that stays:

```python
orders = pl.scan_iceberg("sales.orders", catalog="lakehouse")
pl.sql("SELECT region, SUM(amount) AS revenue FROM orders GROUP BY region").remote(ctx).collect()
```

`run_sql_query` refuses statements that write. Run those on this machine, where the
same names work. This also does `INSERT`, `UPDATE`, `MERGE INTO` and time travel (skill
`polars-sql`):

```python
pn.CatalogResolver("My workspace").install()
ctx = pl.SQLContext()
ctx.register_catalog("lakehouse")
print(ctx.execute("SELECT COUNT(*) FROM lakehouse.sales.orders WHERE status = 'canceled'").collect())
ctx.execute("DELETE FROM lakehouse.sales.orders WHERE status = 'canceled'")   # runs at once, for everyone
```

## Write

```python
result.remote(ctx).sink_iceberg("sales.daily", mode="append", catalog="lakehouse").await_result()
```

Cast `Categorical` and `Enum` columns to `pl.String` before the sink. Iceberg has no
such type, and the query fails with "cannot convert".

`mode="append"` adds rows and `mode="overwrite"` replaces the table. A rerun of an
append job writes the rows twice, so delete the day first, with the SQL above. That
`DELETE`, like `UPDATE` and `MERGE INTO`, runs on the machine that runs the script.
Deleting a whole partition only drops files, while the other two read and rewrite
them there: keep those for small changes.

On serverless, start the cluster in the region of the catalog.
Writing changes a table that others read: be sure that the user asked for it.

## A catalog managed by Polars

A workspace can also have a catalog that Polars Nanook hosts, for teams without
Glue or S3 Tables. Use it by name in remote queries, on a cluster in its region: its
tables can't be read from a laptop. If the *Catalogs* page or
your tools don't offer it, connect Glue or S3 Tables instead.

## Problems

| Message | Cause |
|---|---|
| `catalog "x" is not connected to this workspace` | a wrong name, the wrong workspace, or a connection that wasn't tested |
| `No module named 'pyiceberg'`, `'botocore'` or `'pyarrow'` | the install line above, on the client |

Docs: <https://docs.nanook.polars.io/run/catalogs/>
