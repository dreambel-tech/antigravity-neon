---
name: neon
description: >-
  Inspect and manage Neon.tech serverless Postgres accounts, organizations,
  projects, branches, compute endpoints, schemas, slow queries, and safe SQL
  migrations. Use whenever the user asks about their Neon console, Neon
  databases, Postgres branches, SQL queries, or database performance/connections.
---

# Neon Serverless Postgres

Use the bundled **`neon-community_mcp`** server (`https://mcp.neon.tech/mcp`, authenticated via OAuth 2.0) to inspect and manage Neon resources.

## Workflows

### 1. Account, project & branch inventory
1. List organizations and projects (`list_organizations` / `list_projects`) to identify the right `projectId`.
2. Call `describe_project` (and branch/endpoint listing tools) to inspect branches, compute status (`active` vs `idle`/suspended), autoscaling limits, scale-to-zero settings, and Postgres versions.
3. For a specific branch/database, call `get_database_tables` and `describe_table_schema` before writing or analyzing SQL.

### 2. Connection health & performance diagnostics
1. Inspect compute endpoint settings (autosuspend / scale-to-zero delay, pooler mode) when diagnosing idle connection drops (e.g., Prisma `Error { kind: Closed }`).
2. Check slow queries (`list_slow_queries`) and run `EXPLAIN` (`explain_sql_statement`) to spot missing indexes or heavy scans.
3. Use read-only `SELECT` queries via `run_sql` to inspect `pg_stat_activity`, table sizes, or index usage when requested.

### 3. Safe schema changes & migrations
1. Never run destructive or schema-altering SQL directly on a production branch without explicit confirmation.
2. Prefer Neon's branch-based migration workflow: create a temporary preview/migration branch, test the SQL/migration there, verify schema diff (`compare_database_schema`), and only apply to the target branch after user approval.

## Safety & Troubleshooting
- **Confirm before mutating**: Always state the target `projectId`, `branchId`, and database name and ask for confirmation before creating/deleting projects or branches, running write/DDL SQL, rotating passwords, or modifying endpoints.
- **OAuth sign-in**: If `neon-community_mcp` reports unauthorized, direct the user to **Customizations → Installed → MCP Servers** and click **Authenticate** next to `neon-community_mcp` to sign in to Neon in the browser.
