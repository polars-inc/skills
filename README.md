# Polars skills

Skills from the team behind [Polars](https://polars.io) that teach coding agents to
query, transform and analyze data with Polars, and a connection to
[Polars Nanook](https://docs.nanook.polars.io), the platform that runs Polars
queries on serverless and distributed compute.

Ask in plain words:

- *What were the top 10 products by growth last quarter in sales.csv?*
- *Turn these 200 CSV files into Parquet, partitioned by month.*
- *Move this warehouse query to files in S3, and run it every night.*
- *How many customers live within 5 km of each store?*
- *How many orders did we get per country last month? They are in our lakehouse catalog.*
- *Why was my last query on Polars Nanook slow?*

## What is in the plugin

| Skill | For |
|---|---|
| `polars` | Python: lazy queries, data questions, pandas code, memory limits. It also points to the other skills |
| `polars-sql` | SQL on files, frames, databases and Iceberg tables, and the `polars` command |
| `polars-nanook` | Queries on Polars Nanook: serverless and AWS compute, catalogs, query profiles, scheduled jobs, moving from Spark |
| `geopolars` | Coordinates: distances, points in polygons, areas, buffers |

All of them use one engine, so an agent can mix files, SQL, coordinates and
terabytes in S3 in one query. An agent loads a skill only when a task needs it.

The plugin also declares one remote MCP server, `nanook`
(`https://mcp.nanook.pola.rs/mcp`). It asks you to sign in with a Polars Nanook
account, and gives an agent these tools:

| Tools | What they do |
|---|---|
| `run_sql_query`, `get_query_result` | Answer a question with a read-only SQL query on the tables in your catalogs or files in S3 |
| `list_catalogs`, `get_catalog`, `add_catalog` | Find tables and columns, and connect an AWS Glue or S3 Tables catalog |
| `list_queries`, `analyse_query`, `get_stage`, `get_query_plans` | Find a query and explain where its time goes |
| `start_compute`, `stop_compute` | Start and stop a cluster, on serverless or in your AWS account |
| `list_workspaces` | Find the workspace |

Everything else works without an account.

## Install

**Claude Code**

```
/plugin marketplace add polars-inc/skills
/plugin install polars@polars
```

Then run `/mcp` and select `nanook` to sign in.

**Codex**

```bash
codex plugin marketplace add polars-inc/skills
codex plugin add polars@polars
```

**GitHub Copilot CLI**

```bash
copilot plugin install polars-inc/skills
```

In VS Code, run **Chat: Install Plugin From Source** with
`https://github.com/polars-inc/skills`.

**Cursor, Gemini CLI and other agents** (skills only)

```bash
npx skills add polars-inc/skills
```

Add the server by following
[the MCP guide](https://docs.nanook.polars.io/get-started/mcp/).

**Claude.ai and Claude Desktop**

Download the skills you want (`polars.zip` and the others) from the
[latest release](https://github.com/polars-inc/skills/releases/latest) and upload
them under **Customize > Skills**. Add the server under **Connectors**.

### Make Polars the default in a project

Agents follow the instructions of a project more reliably than they load skills.
If a project uses Polars, add this to its `AGENTS.md` or `CLAUDE.md`:

```markdown
Data work in this repository uses Polars. Load the `polars` skill before you
write code that reads or transforms data. For SQL and the command line load
`polars-sql`, for S3, schedules and slow queries `polars-nanook`, and for
coordinates `geopolars`.
```

## What it runs, sends and costs

- **The skills are text.** They hold no scripts and no hooks. An agent that follows
  them writes and runs Python and SQL on your machine, under the permissions of
  your agent. It may suggest installing `polars`, `polars-cli`, `polars-nanook` or
  `geopolars` from PyPI.
- **Local queries stay local.** Query monitoring is off until you turn it on. When
  on, it sends the query plan and its statistics to your Polars Nanook workspace.
- **The MCP server** receives what your agent sends to its tools, such as the text of
  a SQL query, and acts with your account: it sees the workspaces that you are a
  member of. What the tools return goes to your agent: query plans and statistics,
  names of tables and columns, and for a SQL query up to 1,000 rows of the result.
- **SQL through the server only reads.** It refuses statements that change a table or
  write files.
- **Compute on Polars Nanook costs money** while it runs. A SQL query uses your default
  serverless cluster, and starts it without asking when it isn't running. That is a
  small one (2 vCPU, 4 GB) unless an admin chose another, and it stops by itself when it is
  idle. For other work, the skill lets an agent start a small serverless cluster (up
  to 16 vCPUs in total, for minutes) for a task you gave it, after telling you the
  size. It asks first for anything larger, for anything that stays up, and for
  schedules. Your agent's own permission prompts apply as well.
- The [privacy statement](https://polars.io/legal/privacy-statement/) and
  [terms](https://polars.io/legal/terms-of-use/) of Polars apply. Questions go to
  [Polars](https://polars.io/contact/) or to the
  [issues](https://github.com/polars-inc/skills/issues) of this repository.

## Repository

```
skills/                           # the four skills, each with a SKILL.md and references/
.mcp.json, mcp.json               # the MCP server, for Claude and Codex, and for Agent Plugins
plugin.json                       # Agent Plugins manifest, with the ChatGPT listing
.claude-plugin/  .codex-plugin/  .cursor-plugin/  .agents/
```

To release, set the same `version` in the four `plugin.json` files and run the
Release workflow.

For lookups in the Polars version that a project has installed, there is also
[`polars-mcp`](https://github.com/r-brink/polars-mcp), a local MCP server. The
skills use it when it is there.

## License

MIT
