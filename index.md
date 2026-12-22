---
title: Ethan Wang
---

# Ethan Wang

Data engineer in Toronto. I write about data systems that fail quietly, and about
testing whether AI agents can be trusted with databases.

## Writing

- **[Write it, read it back, compare: four round-trip bugs in dbt-duckdb](dbt-duckdb-round-trip)**
  (December 2026). A date that moved by a month, a decimal that became text, and values
  under the wrong column names.
- **[`WHERE f = 0.1` returned zero rows: a file-pruning bug in PyIceberg](pyiceberg-float-pruning)**
  (December 2026). A 32-bit bound, a 64-bit literal, and a file that was skipped
  without an error.
- **[I ran the same 13 checks against 11 SQL MCP servers. The database role mattered more than the server.](https://facewang753.github.io/mcp-sql-probe/)**
  (December 2026). A survey run in CI: error reporting, read-only mode and limits.

## Projects

- [mcp-sql-probe](https://github.com/faceWang753/mcp-sql-probe): a CI check for MCP
  servers that let an agent run SQL.
- [pg-iceberg-cdc](https://github.com/faceWang753/pg-iceberg-cdc): change data capture
  from Postgres logical replication into Apache Iceberg, with exactly-once commits.
- [toronto-bikeshare-lakehouse](https://github.com/faceWang753/toronto-bikeshare-lakehouse):
  a streaming lakehouse on Redpanda, Iceberg, dbt and DuckDB.

[GitHub](https://github.com/faceWang753) ·
[LinkedIn](https://www.linkedin.com/in/ethan-wang-8867aa2a9)
