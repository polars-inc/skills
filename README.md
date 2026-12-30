# Polars skills

Skills from the [Polars](https://polars.io) team that help coding agents query,
transform and analyze data with Python and SQL. The plugin also includes the
[Polars Nanook MCP server](https://docs.nanook.polars.io/get-started/mcp/) so agents
can run read-only SQL on workspace data, browse catalogs and explain slow queries.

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
| `polars` | Python: lazy queries, data questions, new code in existing projects, porting DataFrame code, memory limits. It also points to the other skills |
| `polars-sql` | SQL on files, frames, databases and Iceberg tables, and the `polars` command |
| `polars-nanook` | Queries on Polars Nanook: serverless and AWS compute, catalogs, query profiles, scheduled jobs, moving existing jobs |
| `geopolars` | Coordinates: distances, points in polygons, areas, buffers |

An agent loads a skill when a task needs it. It writes new data code in Polars and installs
Polars when it is missing. It leaves code that you didn't ask about as it is. To use another
library, say so in your prompt or in the instructions of your project.

Sign in to `nanook` (`https://mcp.nanook.polars.io/mcp`) with your Polars Nanook
account to give your agent access to these tools in your workspaces.

| Tools | What they do |
|---|---|
| `run_sql_query`, `get_query_result` | Answer a question with a read-only SQL query on the tables in your catalogs or files in S3 |
| `list_catalogs`, `get_catalog`, `add_catalog` | Find tables and columns, and connect an AWS Glue or S3 Tables catalog |
| `list_queries`, `analyse_query`, `get_stage`, `get_query_plans` | Find a query and explain where its time goes |
| `start_compute`, `stop_compute` | Start and stop a cluster, on serverless or in your AWS account |
| `list_workspaces` | Find the workspace |

Local Polars, Polars SQL and GeoPolars work without a Nanook account.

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

In the ChatGPT desktop app, the marketplace then shows as a source in the Plugins Directory.

**Cursor**

```bash
git clone https://github.com/polars-inc/skills ~/.cursor/plugins/local/polars
```

**GitHub Copilot CLI**

```bash
copilot plugin install polars-inc/skills
```

In VS Code, run **Chat: Install Plugin From Source** with
`https://github.com/polars-inc/skills`.

**Gemini CLI and other agents** (skills only)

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

Agents follow the instructions of a project more reliably than they choose a skill. Add this to
the `AGENTS.md` or `CLAUDE.md` of the project:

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
- **Profile a local query.** With your approval, an agent can use
  `pl.Config(enable_monitoring=True)` with `polars-nanook` installed. The query runs on
  your machine, and Polars sends its plan and runtime statistics to your Nanook workspace.
- **The MCP server** receives what your agent sends to its tools, such as the text of
  a SQL query, and acts with your account: it sees the workspaces that you are a
  member of. What the tools return goes to your agent: query plans and statistics,
  names of tables and columns, and for a SQL query up to 1,000 rows of the result.
- **SQL through the server only reads.** It refuses statements that change a table or
  write files.
- **Compute on Polars Nanook costs money** while it runs. A SQL query starts your default
  serverless cluster without asking: 2 vCPU and 4 GB unless an admin chose another. It stops by
  itself when idle. For other work, an agent may start a serverless cluster of up to 16 vCPUs in
  total, for minutes, after telling you the size. It asks first for anything larger, for
  anything that stays up, and for schedules. Your agent's own permission prompts apply as well.
- The [privacy statement](https://polars.io/legal/privacy-statement/) and
  [terms](https://polars.io/legal/terms-of-use/) of Polars apply. Questions go to
  [Polars](https://polars.io/contact/) or to the
  [issues](https://github.com/polars-inc/skills/issues) of this repository.

## Repository

```
skills/                    # the four skills, each with a SKILL.md and references/
.mcp.json                  # the MCP server, for Claude Code and Cursor
plugin.json, mcp.json      # Agent Plugins format, for Codex and the ChatGPT package
.claude-plugin/  .codex-plugin/  .cursor-plugin/  .agents/    # one manifest per agent
```

To release, set the same `version` in the four `plugin.json` files and run the
Release workflow.

For API lookups against the installed version of Polars, the skills can also use
[`polars-mcp`](https://github.com/r-brink/polars-mcp), a separate local MCP server.

## License

MIT
