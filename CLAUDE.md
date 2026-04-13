# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**hypercode** is a custom Claude Code skill that provides CLI integration with Dune (duneanalytics.com), a blockchain data analytics platform. It enables querying on-chain data using DuneSQL, managing saved queries, creating dashboards and visualizations, and searching blockchain datasets.

The project is primarily documentation and reference material for the Dune CLI skill, not a traditional software project.

## Project Structure

- **`.agents/skills/dune/`** — Main skill implementation and documentation
  - `SKILL.md` — Complete skill definition, command reference, authentication, and common workflows
  - `references/` — Detailed guides for specific task areas (see below)
- **`skills-lock.json`** — Dependency lock file tracking the Dune skill source from `duneanalytics/skills` on GitHub
- **`tables.md`** — Sample documentation of a Dune blockchain dataset (example output format)

### Reference Documents

The `references/` directory contains focused guides on specific topics:

| File | Purpose |
|------|---------|
| `dunesql-cheatsheet.md` | DuneSQL types, functions, patterns, and common pitfalls |
| `dataset-discovery.md` | Finding and exploring Dune datasets via `dune dataset search` commands |
| `query-management.md` | Creating, reading, updating, and archiving saved queries |
| `query-execution.md` | Running queries (saved and ad-hoc) with execution states and result fetching |
| `visualization-management.md` | Creating and managing charts, tables, and counters on queries |
| `dashboard-management.md` | Creating and updating dashboards with widgets |
| `docs-and-usage.md` | Searching Dune documentation and checking account usage |
| `install-and-recovery.md` | CLI installation, authentication, and troubleshooting |

## Key Concepts

### Authentication

The Dune CLI authenticates via (in priority order):
1. `--api-key` command-line flag
2. `DUNE_API_KEY` environment variable
3. Saved config at `~/.config/dune/config.yaml` (set via `dune auth`)

### DuneSQL

Dune uses **DuneSQL**, a Trino-based SQL dialect, for queries. It supports standard SQL plus blockchain data types (addresses, hashes, etc.). Refer to `dunesql-cheatsheet.md` for common syntax and functions.

### Dataset Categories

- **canonical**: Core blockchain data (blocks, transactions, traces, logs)
- **decoded**: ABI-decoded contract events and function calls
- **spell**: Dune Spellbook curated/transformed tables (e.g., `dex.trades`)
- **community**: Community-contributed datasets

### Query Execution States

Queries progress through: `QUERY_STATE_PENDING` → `QUERY_STATE_EXECUTING` → `QUERY_STATE_COMPLETED` (or failed/cancelled).

### Performance Tiers

- **medium** (default): Standard compute, suitable for most queries
- **large**: Higher compute for complex queries, joins, or heavy aggregations (costs more credits)

## Common Tasks

### Search for Datasets

```bash
dune dataset search --query "uniswap swaps" --categories decoded --include-schema -o json
```

### Run an Ad-hoc Query

```bash
dune query run-sql --sql "SELECT * FROM ethereum.blocks LIMIT 5" -o json
```

### Create and Execute a Saved Query

```bash
dune query create --name "My Query" --sql "SELECT ..." -o json
dune query run <id> --param key=value -o json
```

### Create a Dashboard

```bash
dune dashboard create --name "My Dashboard" \
  --text-widgets '[{"text":"# My Dashboard"}]' \
  --visualization-ids 123,456 -o json
```

## Important Notes

- **Always use `-o json`** on CLI commands. Text output is less detailed and harder to parse.
- **Use `--api-key` via environment variable or saved config**, never on the command line where terminal history might expose it.
- The CLI requires network access; it auto-installs on first use.
- Refer to `SKILL.md` for the complete command reference and workflows.
- When debugging CLI issues, check `install-and-recovery.md` for common failure patterns (not found, auth failure, version mismatch).

## Working with the Skill

This skill is sourced from `duneanalytics/skills` on GitHub (tracked in `skills-lock.json`). To update or maintain the skill:

1. The skill definition is self-contained in `.agents/skills/dune/SKILL.md`
2. Reference documents should be kept aligned with the latest Dune CLI API and DuneSQL features
3. Example workflows in `SKILL.md` should be kept functional and up-to-date with the CLI

## Useful Links

- Dune platform: https://dune.com
- Dune documentation: https://docs.dune.com
- DuneSQL reference: https://docs.dune.com/query-engine
- MCP API / CLI info: https://dune.com/apis-and-connectors