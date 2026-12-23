# Changelog

Changes to this repository and to the DCAST MCP server it describes. Dates are UTC.

## 2026-12-23

### Changed
- Plugin 0.2.3: the plugin README and the multistream skill say whose each key is, who receives it and what it is used for.

## 2026-12-19

### Added
- `gemini-extension.json`: the repository installs as a Gemini CLI extension (`gemini extensions install https://github.com/dcast-tv/dcast-mcp`), remote server `https://api.dcast.pro/mcp`.

### Changed
- Plugin 0.2.2: the plugin README states the one-time site connector setup (pinned version and SHA-256, run only after you say yes) and adds "Recording and the people in it".

## 2026-12-11

### Changed
- The repository root is the connector for every agent: the Claude Code marketplace file (`.claude-plugin/`) left the root and the README no longer leads with one agent. Connect any agent by the URL; the `dcast/` plugin package stays.
- Plugin 0.2.1: the plugin is named `dcast-mcp` (install: `dcast-mcp@dcast-plugins`), shown as DCAST; `plugin.json` names its icon, repository, support, privacy and terms pages.

### Added
- `server.json`: the server's entry in the official MCP Registry, version 1.0.2, now pointing at this repository.
- `SECURITY.md`: how to report a vulnerability, scope and testing rules.
- `LICENSE` at the repository root (MIT, the same text as `dcast/LICENSE`).
- `CHANGELOG.md`.

### Changed
- `README.md` covers every supported agent: Claude, Claude Code, Cursor, Codex, OpenCode, Gemini CLI, Google
  Antigravity and any other MCP client, with the exact setup for each, example requests, all 51 tools grouped by
  area, the 12 recipes, sign-in and permissions, and security and privacy.

## 2026-12-10

### Changed
- Claude Code plugin `dcast` 0.2.0: the README lists all 51 tools and the 12 recipes offered as MCP prompts and
  resources; skills name a software or hardware encoder instead of one product.

## 2026-11-14

### Server
- New tools `ask_paid_tier` and `get_paid_tier_status`: the agent asks the account owner to create a paid
  subscription tier, and the owner approves it in one click on a DCAST page.

## 2026-11-10

### Server
- MCP Registry entry `pro.dcast/dcast` 1.0.1.

## 2026-10-25

### Server
- First MCP Registry entry `pro.dcast/dcast` 1.0.0: remote server `https://api.dcast.pro/mcp`, Streamable HTTP.
