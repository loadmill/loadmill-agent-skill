# Loadmill Agent Skill

The official agent skill for creating, maintaining, validating, syncing, and running Loadmill tests with Loadmill MCP.

## Installation

Download [the latest release](https://github.com/loadmill/loadmill-agent-skill/releases/latest/download/loadmill.zip), extract it, and copy the `loadmill` directory into your agent's project skills directory.

| Agent | Directory |
| --- | --- |
| Cursor | `.cursor/skills/loadmill` |
| Claude Code | `.claude/skills/loadmill` |
| OpenAI Codex | `.agents/skills/loadmill` |
| Goose | `.goose/skills/loadmill` |

The skill requires the [Loadmill MCP server](https://docs.loadmill.com/loadmill-mcp/loadmill-mcp#installation).

## Releasing

Merging a change under `loadmill/` into `master` validates the package, creates an immutable release for the merge commit, and marks it as the latest release automatically.
