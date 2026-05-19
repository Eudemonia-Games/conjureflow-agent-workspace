# Conjureflow Agent Workspace

This is the agent workspace template for Conjureflow: a multimedia AI workflow platform you can author with Claude Code or Codex through the hosted Conjureflow MCP server.

## Why Use This

- Agentic: describe the workflow you want, then let an MCP-capable agent build it through Conjureflow's flow-authoring verbs.
- Modular: compose nodes, subgraphs, loops, and branching instead of building one-off scripts.
- Multimedia-native: Conjureflow is built for text, images, audio, video, 3D assets, storage, and structured data.

## Quick Start

1. Click **Use this template** on GitHub and create your own workspace repository.
2. Clone your new repository.
3. Get a Conjureflow API key from the Conjureflow dashboard when your tenant is provisioned.
4. Configure your agent:
   - Claude Code: edit `.claude/mcp.json`.
   - Codex CLI: add the TOML block from `docs/connecting.md` to `~/.codex/config.toml` and set `CONJUREFLOW_MCP_TOKEN` in your shell.
5. Open this workspace in Claude Code or Codex.
6. Ask your agent: "Read the Conjureflow instructions and build me a flow that summarizes a URL."

## What's In This Template

```text
.
|-- README.md
|-- AGENTS.md
|-- PROMPTS.md
|-- .claude/
|   |-- mcp.json
|   `-- skills/conjureflow/SKILL.md
|-- docs/
|   |-- connecting.md
|   |-- flow-shape.md
|   |-- lifecycle.md
|   `-- verb-catalog.md
`-- examples/
    |-- 01-empty-flow.json
    |-- 02-single-llm-call.json
    |-- 03-template-chained.json
    |-- 04-foreach-subgraph.json
    `-- 05-conditional-routing.json
```

The workspace is for agent use. It does not run Conjureflow locally, store real tenant secrets, or mirror flow state from the server. The Conjureflow MCP server is the source of truth for persisted flows.

## Connecting Your Agent

Start with [docs/connecting.md](docs/connecting.md). The live hosted MCP endpoint is:

```text
https://api.conjureflow.ai/api/mcp
```

Use an API key issued for your tenant. Keep it out of committed files.

## Common Prompts

See [PROMPTS.md](PROMPTS.md) for ready-to-paste prompts you can give your agent when creating, modifying, validating, or running flows.

## Going Further

The Conjureflow API endpoint is live. The public marketing site and tenant dashboard are still in product rollout. Until those land, use the canonical project repository for current status:

https://github.com/Eudemonia-Games/conjureflow

## Local Secret Scanning

This template ships with a husky-managed pre-commit hook that runs [gitleaks](https://github.com/gitleaks/gitleaks) against your staged changes before each commit. The Conjureflow MCP server uses tenant API keys; this hook helps prevent accidentally committing one.

To enable on your clone:

```bash
npm install
```

That installs husky as a devDependency and the `prepare` script auto-registers the hook.

You also need gitleaks installed separately (it's a Go binary, not npm):

- macOS: `brew install gitleaks`
- Windows: `winget install gitleaks` or [download from releases](https://github.com/gitleaks/gitleaks/releases)
- Linux: see [installation docs](https://github.com/gitleaks/gitleaks#installing)

The hook runs `gitleaks protect --staged` on every commit and rejects the commit if any known secret pattern is found. To bypass for an intentional commit (e.g. a sanitized example secret in test fixtures), use `git commit --no-verify`.

This repo also has GitHub server-side secret-scanning + push protection enabled, so any push containing a known secret pattern is rejected at the remote even if a local hook is bypassed. Forks and template-uses do NOT inherit these settings automatically — enable them in your repo's Security settings.

## Support

Use GitHub Issues in your generated workspace for local workspace problems. For Conjureflow service issues, follow the support channel provided during tenant onboarding.

## License

MIT. See [LICENSE](LICENSE).
