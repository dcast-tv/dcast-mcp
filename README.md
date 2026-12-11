# DCAST MCP connector for AI agents

Connect your AI agent to [DCAST](https://dcast.pro): run live streams, multistream to YouTube, Twitch and Facebook,
upload and publish videos, and put players on your sites — by asking your agent. DCAST hosts, transcodes and delivers
the video you send it; it does not generate video.

One server for every agent:

```
https://api.dcast.pro/mcp
```

Streamable HTTP. Agents that support OAuth sign in on DCAST's own page — no client ID, no secret. Agents without
OAuth use a DCAST Partner API key as `Authorization: Bearer <key>`. You need a DCAST account; every plan can connect,
including the free one.

## Connect your agent

| Agent | How it signs in | Step-by-step guide |
|---|---|---|
| Claude (claude.ai, Desktop, mobile) | OAuth, custom connector | https://dcast.pro/docs/claude-connector |
| Claude Code | OAuth, plugin from this repository (below) | https://dcast.pro/docs/claude-connector |
| Cursor | OAuth, one-click install | https://dcast.pro/docs/cursor-connector |
| Codex | OAuth, `codex mcp add` | https://dcast.pro/docs/codex-connector |
| Gemini CLI | API key | https://dcast.pro/docs/gemini-cli-connector |
| Google Antigravity | API key | https://dcast.pro/docs/antigravity-connector |
| OpenCode | OAuth, `opencode mcp auth` | https://dcast.pro/docs/opencode-connector |
| Any other MCP client | OAuth or API key, server URL above | https://dcast.pro/docs/ai-agent-video-hosting |

## Claude Code plugin

This repository is also a Claude Code plugin marketplace. In Claude Code:

```
/plugin marketplace add dcast-tv/dcast-mcp
/plugin install dcast@dcast-plugins
```

Or from a shell:

```
claude plugin marketplace add dcast-tv/dcast-mcp
claude plugin install dcast@dcast-plugins
```

Then run `/mcp`, choose the `dcast` server and *Authenticate*. Plugin details, tools and skills:
[dcast/README.md](dcast/README.md).

## More

- What agents can do with DCAST: https://dcast.pro/docs/ai-agent-video-hosting
- API documentation: https://dcast.pro/docs
- Privacy: https://dcast.pro/privacy
- Support: support@dcast.pro
- License: MIT
