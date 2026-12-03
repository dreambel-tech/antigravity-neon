# Neon Plugin for Antigravity

> **Unofficial, community-maintained plugin** by [GuenoleK](https://github.com/GuenoleK) ([Dreambel Tech](https://github.com/dreambel-tech)). Not affiliated with or endorsed by Neon, Inc. / Databricks.

Connect [Google Antigravity](https://antigravity.google) to your [Neon](https://console.neon.tech/) serverless PostgreSQL organizations, projects, branches, compute endpoints, schemas, slow queries, and safe SQL migrations.

## Install

```bash
agy plugin install https://github.com/dreambel-tech/antigravity-neon
```

After installation:

1. In Antigravity, open **Customizations → Installed → MCP Servers** *(restart Antigravity App if the newly installed plugin does not appear immediately)*.
2. Click **Authenticate** next to `neon-community_mcp` and complete browser sign-in with your Neon account (uses native OAuth 2.0 PKCE — no manual API key needed).

> Uses the `neon-community` plugin ID so it will never collide with any future official Neon plugin.

### Alternative: API Key Auth (Headless / CLI)

If you prefer a static Neon API key instead of OAuth, update `mcp_config.json`:

```json
{
  "mcpServers": {
    "mcp": {
      "serverUrl": "https://mcp.neon.tech/mcp",
      "headers": {
        "Authorization": "Bearer ${NEON_API_KEY}"
      },
      "variables": [
        {
          "name": "NEON_API_KEY",
          "title": "Neon API Key",
          "description": "Personal Neon API key from Neon Console -> Account Settings -> API keys.",
          "link": "https://console.neon.tech/app/settings/api-keys"
        }
      ]
    }
  }
}
```

## What's Included

| Component | Description |
| --- | --- |
| **MCP Server (`neon-community_mcp`)** | Connects to Neon's official hosted Streamable HTTP MCP server (`https://mcp.neon.tech/mcp`) with native OAuth 2.0 (CIMD/DCR + PKCE). |
| **Skill (`/neon`)** | Guides project/branch inventory, schema inspection, connection & slow-query diagnostics, and branch-first safe SQL migrations. |
| **Rules (`rules/AGENTS.md`)** | Requires explicit confirmation before mutating databases/branches and prohibits echoing raw connection strings or passwords. |

## Requirements

- [Antigravity](https://antigravity.google) (App, CLI, or IDE)
- A Neon account (`https://console.neon.tech`)
- Zero local runtime dependencies (pure remote HTTPS MCP configuration)

## Example Prompts

- *"List my Neon projects, branches, and active compute endpoints"*
- *"Inspect database tables, schema, and connection health for a Neon project"*
- *"Check slow queries and compute usage on my Neon database"*

## Security

See [SECURITY.md](./SECURITY.md) for OAuth credential handling, zero-local-code architecture, and vulnerability reporting.

## License & Legal Disclaimer

Licensed under the [MIT License](./LICENSE).

- **Trademarks**: "Neon" is a trademark of Neon, Inc. / Databricks. "PostgreSQL" is a trademark of the PostgreSQL Community Association of Canada. "Antigravity" is a trademark of Google LLC. All trademarks, service marks, and product names are the property of their respective owners.
- **No Affiliation**: This repository is an independent open-source project and is not affiliated with, endorsed by, sponsored by, or officially supported by Neon, Inc., Databricks, or Google LLC.
- **Icon**: The bundled `assets/logo.svg` is an original geometric icon created for this plugin under the MIT License and is not an official Neon trademark.
- **Third-Party Terms**: Your use of Neon's official hosted MCP server is subject to Neon's own Terms of Service and Privacy Policy.
