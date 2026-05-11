# Connecting Agents

The live Conjureflow MCP endpoint is:

```text
https://api.conjureflow.ai/api/mcp
```

Use a tenant API key issued for your Conjureflow tenant. Never commit the key.

## Claude Code

Edit `.claude/mcp.json` and replace the placeholder:

```json
{
  "mcpServers": {
    "conjureflow": {
      "type": "http",
      "url": "https://api.conjureflow.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer <your-tenant-api-key>"
      }
    }
  }
}
```

Restart Claude Code after changing MCP configuration so the client reloads the server.

## Codex CLI

Add this block to `~/.codex/config.toml`:

```toml
[mcp_servers.conjureflow]
url = "https://api.conjureflow.ai/api/mcp"
bearer_token_env_var = "CONJUREFLOW_MCP_TOKEN"
enabled = true
startup_timeout_sec = 20
tool_timeout_sec = 60
```

Set the token in the same shell that launches Codex:

```powershell
$env:CONJUREFLOW_MCP_TOKEN = "<your-tenant-api-key>"
codex mcp list
codex
```

On macOS or Linux:

```bash
export CONJUREFLOW_MCP_TOKEN="<your-tenant-api-key>"
codex mcp list
codex
```

## Verify

Ask your agent:

```text
Use the configured Conjureflow MCP server. Call ping and confirm tenant_authenticated is true. Do not print or save my bearer token.
```

If the server does not appear, check the config file path, restart the agent, and confirm the environment variable is set in the launching shell.

If `ping` returns `tenant_authenticated: false`, check the API key value and bearer-token configuration.
