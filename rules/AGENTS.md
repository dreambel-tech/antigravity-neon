# Neon Plugin Rules

- Before executing any mutating or destructive Neon operation (`create_project`, `delete_project`, `create_branch`, `delete_branch`, `reset_postgres_role_password`, endpoint/compute changes, or write/DDL statements via `run_sql` / `run_sql_transaction`), state the exact target `projectId`, `branchId`, database name, and action, and confirm with the user unless they explicitly instructed that exact operation.
- Never print raw PostgreSQL connection strings, database passwords, auth tokens, or Neon API keys in chat responses unless the user explicitly asks for a specific credential.
- When multiple Neon organizations or projects exist, list and confirm the target project/branch before making changes.
