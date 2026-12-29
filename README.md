# API for Social Media

**Let your AI agent publish to social networks and read social data.**

The `api-for-social-media` plugin gives Claude, Codex, Cursor and other agents
working knowledge of [API for Social Media](https://apiforsocialmedia.com)
([docs](https://docs.apiforsocialmedia.com)): one API to publish and schedule
posts on Instagram, Facebook, TikTok, LinkedIn, X, YouTube, Reddit, Pinterest,
Threads, Bluesky, Telegram, Snapchat and Google Business Profile, and to look
up public posts and profiles on 14 platforms.

It ships two parts: the **API for Social Media connector**, a remote MCP
server at `https://api.apiforsocialmedia.com/mcp` with 21 tools (one per API
operation, OAuth sign-in in the browser), and the **`api-for-social-media`
skill**, which teaches the agent when and how to use them: asking before a
post goes out, never publishing twice, time zones, media rules, credits and
per-platform pagination.

## What your agent can do with it

- **Publish and schedule:** text, images and video to one or more connected
  social accounts, now or at a set time, or saved as a draft.
- **Look after posts:** reschedule, edit, send now, retry a failed channel,
  delete and read engagement per channel.
- **Connect accounts:** get a link that connects a social account for
  publishing, and see which channels need reconnecting.
- **Read public social data:** recent posts for a handle, hashtag or keyword
  and the profile behind a handle, with no account to connect.
- **Get told what happened:** webhooks for published, failed and expired.

## Install

**Claude Code from this repo:**

```
/plugin marketplace add juicer-io/api-for-social-media-skills
/plugin install api-for-social-media@api-for-social-media-skills
```

**Claude Code, connector only:**

```bash
claude mcp add --transport http api-for-social-media https://api.apiforsocialmedia.com/mcp
```

**Claude and Claude Desktop:** open **Customize → Connectors**, select
**+ Add**, then **Add custom connector** and enter the URL
`https://api.apiforsocialmedia.com/mcp`.

**Codex:**

```bash
codex mcp add api-for-social-media --url https://api.apiforsocialmedia.com/mcp
codex mcp login api-for-social-media
```

**Cursor:** add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "api-for-social-media": {
      "url": "https://api.apiforsocialmedia.com/mcp"
    }
  }
}
```

**The skill in any other agent:**

```bash
npx skills add juicer-io/api-for-social-media-skills
```

Or copy the folder straight into your agent's skills directory:

```bash
cp -r skills/api-for-social-media ~/.claude/skills/
```

Setup for every client is in the
[MCP server guide](https://docs.apiforsocialmedia.com/mcp-server).

**Then just ask:** "which channels do I have connected?", "schedule this for
Instagram and LinkedIn tomorrow at 8am", "did yesterday's post go out
everywhere? Retry whatever failed", "pull the last posts from @nasa on TikTok
and YouTube".

## What you need

An API for Social Media account with a plan. Until the account has chosen a
plan, only the account tool answers and it returns a link to the plan picker.
Plans and what they include are on the
[pricing page](https://apiforsocialmedia.com/pricing).

## What it runs and sends

The plugin contains no scripts or binaries: a skill (Markdown) and a one-line
reference to the connector URL. Nothing in it holds a secret.

- **Connector path:** your agent calls `https://api.apiforsocialmedia.com/mcp`.
  Sign-in is OAuth 2.1 in your browser; API for Social Media issues an API key
  that your agent's client stores and sends as a Bearer token on each tool
  call. Tool arguments (post text, media URLs, channel ids, search terms) are
  the only data sent. You can revoke the key on the dashboard's **API** page
  at any time.
- The skill never reads a key from your environment or files, and never calls
  the API outside the connector.
- Only authorize clients you trust: a connected client can publish to every
  channel of the account.

Privacy policy: https://apiforsocialmedia.com/privacy. Terms:
https://apiforsocialmedia.com/terms.

## In this repo

| Path | What it is |
| -- | -- |
| `.claude-plugin/` | `plugin.json`, `marketplace.json` and `icon.png` for Claude (claude.ai, Cowork, Claude Code) |
| `.cursor-plugin/` | `plugin.json` and `marketplace.json` for Cursor |
| `skills/api-for-social-media/` | The skill, one `SKILL.md` |
| `.mcp.json` | The remote MCP server, for agents that read it from the repo |
| `server.json` | The entry for the official MCP Registry, published by `.github/workflows/publish-mcp-registry.yml` when it changes on `main` |
| `hermes/` | Hermes Agent plugin: `plugin.json`, `mcp.json`, the skill and a README with the sign-in steps |

## License

MIT. API for Social Media is a product of [Juicer.io](https://www.juicer.io).
