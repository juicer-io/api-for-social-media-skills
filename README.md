# API for Social Media: agent skills and plugins

Agent skills and plugin manifests for [API for Social Media](https://apiforsocialmedia.com),
so Claude, Codex, Cursor, Hermes and other agents can drive its API and MCP server
(`https://api.apiforsocialmedia.com/mcp`).

This repo is a skeleton. It follows the layout of
[juicer-io/skills](https://github.com/juicer-io/skills), Juicer's repo for the same thing:

| Path | What goes there |
| -- | -- |
| `.claude-plugin/` | `plugin.json`, `marketplace.json` and `icon.png` for Claude (claude.ai, Cowork, Claude Code) |
| `.cursor-plugin/` | `plugin.json` and `marketplace.json` for Cursor |
| `hermes/` | The Hermes plugin: `plugin.json`, `mcp.json`, its own copy of the skill |
| `skills/` | One folder per skill, each with a `SKILL.md` |
| `.mcp.json` | The remote MCP server, for agents that read it from the repo |
| `server.json` | (not added yet) The entry for the official MCP Registry |

Not copied yet: Juicer's `.github/workflows/publish-mcp-registry.yml` publishes `server.json` to
the MCP Registry on every push that changes it. Add it together with `server.json`, once the
MCP server is ready to be listed.
