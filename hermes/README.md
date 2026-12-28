# API for Social Media for Hermes Agent

API for Social Media connects Hermes to your
[API for Social Media](https://apiforsocialmedia.com) account. Publish and
schedule posts on 13 social networks, read how a post did, and look up public
social posts and profiles for a handle, hashtag or keyword.

## Install

```bash
hermes plugins install juicer-io/api-for-social-media-skills/hermes
hermes plugins enable api-for-social-media
```

Hermes installs a plugin switched off, so the second command turns it on.

## Sign in

This package's `mcp.json` names the server, but it cannot sign you in. Add the
server to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  api-for-social-media:
    url: https://api.apiforsocialmedia.com/mcp
    auth: oauth
    trust: untrusted
```

An entry in `config.yaml` replaces this package's entry for the same server, so
keep `trust: untrusted`: with it, Hermes asks you before every tool call that
is not marked read-only. Then sign in and check the connection:

```bash
hermes mcp login api-for-social-media
hermes mcp test api-for-social-media
```

Start a new session, or run `/reload-mcp`, so Hermes loads the tools.

You need an API for Social Media account. Sign up at
https://app.apiforsocialmedia.com/sign-up.

## What this package does

- It contains no local code: it adds one skill and one remote MCP server
  (https://api.apiforsocialmedia.com/mcp).
- Hermes stores the sign-in token. None is in the package. You can review or
  revoke access at any time on the API page of your dashboard at
  https://app.apiforsocialmedia.com.
- Every tool call goes to API for Social Media (api.apiforsocialmedia.com) and
  acts on your own account.
- What the tools return reaches your model provider through the session: your
  connected channels, your drafts, scheduled and published posts, post
  analytics, webhooks, and the public posts and profiles a lookup returns.
- The tool list comes from the server at run time, so a pinned commit does not
  fix it. The current list is at https://docs.apiforsocialmedia.com/mcp-tools.
- There is no background process and no self-update, and the package itself
  sends no telemetry.

## What the tools can change

Hermes asks before each of these, because the package marks the server
untrusted:

- **Publishing tools** send posts to your connected social accounts. A
  published post is public. They can also edit, reschedule, retry and delete
  posts.
- **Channel tools** return a link you open in a browser to connect a social
  account, and can disconnect one.
- **Webhook tools** create, change and delete webhooks.
- **Data lookups** (`get_data_posts`, `get_data_profiles`) spend credits per
  call.

Publishing needs a plan or a trial. The server answers with an error that says
so when a call is outside your plan.

## Files

`plugin.json`, `mcp.json`, `skills/api-for-social-media/SKILL.md`, this README
and `LICENSE`. The skill is a copy of `skills/api-for-social-media/SKILL.md` at
the root of this repository, without the `metadata` line that is specific to
another agent.

## Links

- Docs: https://docs.apiforsocialmedia.com/mcp-server
- Privacy: https://apiforsocialmedia.com/privacy
- Terms: https://apiforsocialmedia.com/terms
