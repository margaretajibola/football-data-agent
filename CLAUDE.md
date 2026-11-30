# CLAUDE.md

This file guides Claude Code (claude.ai/code) when working in this repo.

## What this is

A data pipeline (football-data.org → Postgres) plus an analyst agent that answers football questions by querying the database through an MCP server (`list_views`, `describe_view`, `run_query`) and showing the SQL it ran.

## Running it and the tests

- Pipeline: `python3 -m pipeline.run`
- App: `streamlit run agent/ui.py`
- MCP server check: `python3 test_mcp.py`
- Read-only role check: `python3 check_readonly.py`
- Evals: `python3 -m evals.run_evals` (or `... Q03 Q17` for specific cases)

## Rules

- **The agent only ever uses `READONLY_DATABASE_URL`** (the `agent_readonly` role). Never give the agent, the MCP server, or `evals/` the main `DATABASE_URL` — that stays with the pipeline only.
- Never commit secrets. Keys and connection strings live in `.env` (gitignored); only `.env.example` is tracked.
