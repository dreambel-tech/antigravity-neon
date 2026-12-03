# Security Policy

## Architecture & Network Scope

This plugin executes **zero local code** and bundles **zero third-party dependencies**. It is a declarative Antigravity plugin pointing strictly to Neon's official hosted MCP endpoint:

- **`https://mcp.neon.tech/mcp`** — Authenticated via Antigravity's native OAuth 2.0 PKCE flow (tokens are managed locally by Antigravity and refreshed automatically).

## Credential Handling & Guardrails

- No API keys, tokens, or secrets are stored in this repository.
- `rules/AGENTS.md` enforces confirmation before any mutating or destructive operation (branch/project creation or deletion, DDL/DML writes, password resets, compute changes) and forbids printing raw PostgreSQL connection strings, passwords, or API keys in chat output.
- You can revoke access at any time from your Neon account settings or by signing out of `neon-community_mcp` in Antigravity (**Customizations → Installed → MCP Servers**).

## Reporting a Vulnerability

If you discover a security issue in this plugin, please report it privately via [GitHub Security Advisories](https://github.com/dreambel-tech/antigravity-neon/security/advisories/new) instead of opening a public issue.
