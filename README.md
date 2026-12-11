# DCAST MCP Server

**Let your AI agent run live streams, multistream, host videos and put players on websites, on your own
[DCAST](https://dcast.pro) account.**

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=flat-square)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DCAST&connectorUrl=https%3A%2F%2Fapi.dcast.pro%2Fmcp)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-pro.dcast%2Fdcast-0A66C2?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=pro.dcast)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

```
https://api.dcast.pro/mcp
```

A hosted, remote MCP server (Streamable HTTP). Nothing to install, build or run: point your agent at the URL above
and sign in with your DCAST account. DCAST hosts, transcodes and delivers the video you send it; it does not generate
video.

- **Live:** create a stream, get RTMP, SRT or WHIP (browser) ingest settings, check the encoder signal, go live, end.
- **Multistream:** forward one broadcast to YouTube, Twitch, Facebook, Instagram, TikTok, Kick or any RTMP server.
- **Video hosting:** import from a link or upload, follow processing, set visibility and paid access, get embed code.
- **Websites:** responsive player and chat embed codes, allowed embed domains, playlists, video rooms.
- **The whole DCAST Partner API:** every documented operation is reachable, checked against the API's own contract.

## Contents

- [Connect your agent](#connect-your-agent)
- [Try it](#try-it)
- [Tools](#tools)
- [Recipes](#recipes)
- [Sign-in and permissions](#sign-in-and-permissions)
- [Security and privacy](#security-and-privacy)
- [Claude Code plugin](#claude-code-plugin)
- [Support](#support)

## Connect your agent

You need a DCAST account at [dcast.pro](https://dcast.pro). Every plan can connect, including the free one; what you
can do follows your plan exactly as on the website and in the API.

| Agent | Sign-in | Guide |
|---|---|---|
| Claude (claude.ai, Desktop, mobile) | OAuth | [dcast.pro/docs/claude-connector](https://dcast.pro/docs/claude-connector) |
| Claude Code | OAuth | [dcast.pro/docs/claude-connector](https://dcast.pro/docs/claude-connector) |
| Cursor | OAuth | [dcast.pro/docs/cursor-connector](https://dcast.pro/docs/cursor-connector) |
| Codex | OAuth | [dcast.pro/docs/codex-connector](https://dcast.pro/docs/codex-connector) |
| OpenCode | OAuth | [dcast.pro/docs/opencode-connector](https://dcast.pro/docs/opencode-connector) |
| Gemini CLI | Partner API key | [dcast.pro/docs/gemini-cli-connector](https://dcast.pro/docs/gemini-cli-connector) |
| Google Antigravity | Partner API key | [dcast.pro/docs/antigravity-connector](https://dcast.pro/docs/antigravity-connector) |
| Any other MCP client | OAuth or Partner API key | [dcast.pro/docs/ai-agent-video-hosting](https://dcast.pro/docs/ai-agent-video-hosting) |

With OAuth you sign in on DCAST's own page; there is no client ID or secret to copy. A Partner API key is created in
your DCAST account under API keys; never paste it into a chat.

<details>
<summary><b>Claude</b> (claude.ai, Desktop, mobile)</summary>

Click **Add to Claude** above, or open *Customize → Connectors*, select *Add*, then *Add custom connector*, name it
`DCAST` and paste `https://api.dcast.pro/mcp`. Claude opens the DCAST sign-in page when it first needs your account.
</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http --scope user dcast https://api.dcast.pro/mcp
```

Then run `/mcp`, choose `dcast` and *Authenticate*. Or install the [plugin](#claude-code-plugin) from this repository,
which adds three skills as well.
</details>

<details>
<summary><b>Cursor</b></summary>

Use the one-click install on [dcast.pro/docs/cursor-connector](https://dcast.pro/docs/cursor-connector), or add the
server to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "dcast": {
      "url": "https://api.dcast.pro/mcp"
    }
  }
}
```
</details>

<details>
<summary><b>Codex</b></summary>

```bash
codex mcp add dcast --url https://api.dcast.pro/mcp
```

Codex opens the DCAST sign-in page in your browser. Where no browser can open, run
`codex mcp login dcast --no-browser`. `codex mcp list` shows the server as signed in.
</details>

<details>
<summary><b>OpenCode</b></summary>

In `opencode.json` (project root) or `~/.config/opencode/opencode.json` (all projects):

```json
{
  "mcp": {
    "dcast": {
      "type": "remote",
      "url": "https://api.dcast.pro/mcp"
    }
  }
}
```

Then run `opencode mcp auth dcast`.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Put your Partner API key into the `DCAST_API_KEY` environment variable, then:

```bash
gemini mcp add --transport http --scope user --header 'Authorization: Bearer $DCAST_API_KEY' dcast https://api.dcast.pro/mcp
gemini mcp list
```

The single quotes keep `$DCAST_API_KEY` a reference to the variable, so the key itself is not written into the
settings file.
</details>

<details>
<summary><b>Google Antigravity</b></summary>

Open *… → MCP Servers → Manage MCP Servers → View raw config* and add to `mcp_config.json`:

```json
{
  "mcpServers": {
    "dcast": {
      "serverUrl": "https://api.dcast.pro/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_DCAST_API_KEY"
      }
    }
  }
}
```

The key stands in this file as plain text: keep it in the configuration for all projects
(`~/.gemini/config/mcp_config.json`), not in a project folder you share.
</details>

<details>
<summary><b>Any other MCP client</b></summary>

Server URL `https://api.dcast.pro/mcp`, transport Streamable HTTP. Clients that support MCP authorization discover
the sign-in from `https://api.dcast.pro/.well-known/oauth-protected-resource/mcp` and register themselves
automatically. Other clients send a DCAST Partner API key as `Authorization: Bearer <key>`.
</details>

## Try it

Once connected, ask your agent in plain words:

- "Create a stream called *Sunday Service* for SRT and tell me what to put in my encoder."
- "Is the encoder signal arriving? If it is, start the broadcast."
- "Restream *Weekly Show* to YouTube and Twitch."
- "Import https://dcast.tv/samples/dcast-sample.mp4 as a video called *Review import* and give me the embed code when
  it is ready." (a public 18 MB sample served by DCAST)
- "Make my latest video link-only and give me the responsive embed code."
- "Allow only example.com to embed my player."
- "Create a video room for tomorrow at 15:00 UTC and give me the join link."
- "Set up a password-protected broadcast for our employees."
- "How much storage do I have left on my plan?"

## Tools

51 tools. Each carries a title and MCP annotations (read-only, destructive, idempotent, open-world), so your agent
runs reads freely and asks you before anything that changes or deletes data.

**Kind:** `read` changes nothing · `create` adds or starts something · `change` edits or ends something ·
`delete` removes it for good and needs the delete permission.

<details open>
<summary><b>Live streams</b> (10)</summary>

| Tool | What it does | Kind |
|---|---|---|
| `list_streams` | Stream cards with access mode, recording, live state, viewers and playback links | read |
| `get_stream` | One stream: protocol, access mode, recording, ingest addresses (RTMP, SRT, WHIP), playback links | read |
| `get_stream_status` | Whether it is live, whether the encoder signal is arriving, viewers and duration | read |
| `create_stream` | New stream card with ingest addresses for RTMP, SRT or WHIP (browser) | create |
| `start_stream` | Start the broadcast for viewers once the encoder is sending | create |
| `update_stream` | Title, description, access mode or paid access | change |
| `end_stream` | End the broadcast; the card stays for the next one | change |
| `delete_stream` | Delete a stream card | delete |
| `reveal_stream_key` | The secret stream key and full ingest URLs, only when you ask for them | read |
| `get_stream_embed_codes` | Player and chat embed code for a website | read |
</details>

<details open>
<summary><b>Videos</b> (9)</summary>

| Tool | What it does | Kind |
|---|---|---|
| `list_videos` | Videos, newest first, filtered by status, visibility or a search term | read |
| `get_video` | One video: title, visibility, duration, resolution, status, playback links | read |
| `get_video_status` | Upload and processing progress, with an ETA when known | read |
| `import_video_from_url` | Import a video from a direct file link; DCAST downloads, stores and transcodes it | create |
| `get_import_status` | Progress of an import and the id of the created video | read |
| `create_video_upload` | A one-time upload link; the file goes straight to DCAST, not through the agent | create |
| `update_video` | Title, description, visibility, site placement or paid access | change |
| `delete_video` | Delete a video with its files | delete |
| `get_video_embed_code` | Embed code and URL for a video | read |
</details>

<details>
<summary><b>Restreams and embedding</b> (4)</summary>

| Tool | What it does | Kind |
|---|---|---|
| `list_restreams` | Restream setups and their destinations; destination keys are never shown | read |
| `create_restream` | Forward a stream to YouTube, Twitch, Facebook, Instagram, TikTok, Kick or custom RTMP | create |
| `get_embed_domains` | Websites allowed to show your player and chat | read |
| `set_embed_domains` | Replace the list of websites allowed to embed | change |
</details>

<details>
<summary><b>Video rooms</b> (7)</summary>

| Tool | What it does | Kind |
|---|---|---|
| `list_rooms` | Meetings, webinars and broadcast rooms with status, seats and join link | read |
| `get_room` | One room: settings, planned times and the join link | read |
| `create_room` | New room with a join link; it goes live when the first person joins | create |
| `start_room` | Admit a room under the plan; rarely needed | create |
| `update_room` | Seats, recording, chat, screen share, guest video and audio, waiting room, planned times | change |
| `end_room` | End the meeting for everyone; the room and its link stay | change |
| `delete_room` | Delete a room; a room with recordings is cancelled and its recordings kept | delete |
</details>

<details>
<summary><b>Playlists</b> (7)</summary>

| Tool | What it does | Kind |
|---|---|---|
| `list_playlists` | Playlists with title, visibility and item count | read |
| `get_playlist` | One playlist with its videos and streams in order | read |
| `create_playlist` | New empty playlist | create |
| `add_item_to_playlist` | Append a video or stream | create |
| `update_playlist` | Title, description, visibility, or show it as a row of your DCAST site | change |
| `remove_item_from_playlist` | Remove an item; the video or stream itself stays | change |
| `delete_playlist` | Delete a playlist; its videos and streams stay | delete |
</details>

<details>
<summary><b>Account, websites and paid access</b> (7)</summary>

| Tool | What it does | Kind |
|---|---|---|
| `get_account` | The connected account, its plan and the access you granted | read |
| `get_account_analytics` | Views, storage use and content counts over a period | read |
| `get_storage_quota` | Storage used and the allowance of your plan | read |
| `ask_site_access` | Ask the owner, on a DCAST approval page, to let a website the agent built call DCAST from its server | create |
| `get_site_access_status` | Status of that request | read |
| `ask_paid_tier` | Ask the owner, on a DCAST approval page, to create a paid subscription tier with the stated terms | create |
| `get_paid_tier_status` | Status of that request | read |
</details>

The two `ask_` tools only send a request to the account owner; nothing is created or charged until the owner approves
it on DCAST.

<details>
<summary><b>Documentation and the full Partner API</b> (7)</summary>

| Tool | What it does | Kind |
|---|---|---|
| `dcast_search_docs` | DCAST's published documentation, word for word, with source links | read |
| `dcast_get_recipe` | Step-by-step tool-call sequences for common jobs | read |
| `dcast_find_operation` | Find a Partner API operation by what you want to do | read |
| `dcast_describe_operation` | The exact request of an operation, from the API's own OpenAPI document | read |
| `dcast_read_operation` | Call a documented GET operation | read |
| `dcast_call_operation` | Call a documented POST, PUT or PATCH operation; arguments are checked first | change |
| `dcast_delete_operation` | Call a documented DELETE operation | delete |
</details>

These reach every documented operation of the [DCAST Partner API](https://dcast.pro/docs) (webhooks, booking,
notifications, analytics, site and domains and more), and only documented ones:
[OpenAPI document](https://api.dcast.pro/api/v1/docs/openapi.json).

## Recipes

Twelve step-by-step recipes, offered as MCP prompts, as MCP resources (`dcast://recipes/<name>`) and through
`dcast_get_recipe`:

| Recipe | For |
|---|---|
| `embed-live-player-and-chat-on-a-website` | A stream, with or without chat, inside your own web page |
| `private-password-broadcast-for-employees` | A broadcast only staff, members or paying guests can watch |
| `company-radio-station-on-the-website` | A recurring audio-first show embedded on a company site |
| `restream-to-youtube-twitch` | Stream once, appear on other platforms too |
| `sell-access-to-a-broadcast-or-video` | Pay-per-view for one broadcast or one video |
| `upload-a-video-to-vod` | A video file or a public link to one |
| `website-page-with-videos` | A page, gallery or course section with several videos |
| `webhooks-and-status-polling` | React to a stream going live or a video becoming ready |
| `website-with-my-videos` | A website, built by the agent, that shows your videos |
| `customize-my-dcast-site` | Your own site on DCAST, at your `<name>.dcast.tv` address or your own domain |
| `video-site-with-paid-subscription` | Videos watched by paying members |
| `move-a-paid-library-from-vimeo` | Move a hosted or paid library from Vimeo or another platform |

## Sign-in and permissions

- **OAuth 2.1** with automatic client registration. Protected resource metadata:
  `https://api.dcast.pro/.well-known/oauth-protected-resource/mcp`. Scopes: `dcast:read`, `dcast:write`,
  `dcast:delete`.
- On the DCAST sign-in page you choose the access you grant per area (streams, videos, restreams, rooms, playlists,
  analytics and more) and per level (read, operate, manage). The agent sees nothing outside the areas you allow.
- A **Partner API key** works for clients without OAuth; the key's own access level (read only, standard, full)
  applies.
- **Disconnect** at any time: OAuth sign-ins are listed in your DCAST account under API keys; disable the entry and the
  agent gets no further access.

## Security and privacy

- **Nothing runs on your machine.** This repository holds documentation, skill files and configuration that point at
  `https://api.dcast.pro/mcp`; no local code, hooks or scripts.
- **What is sent:** when the agent calls a tool, the tool's arguments (for example a title or a stream id) and your
  access token go to `https://api.dcast.pro/mcp`, which passes them to the DCAST Partner API. Nothing else from your
  conversation is sent.
- **Video files never pass through the agent:** an upload goes from your computer straight to the upload link DCAST
  gives; an import is downloaded by DCAST from the link you provide.
- **Stream keys are hidden** in every answer; one is shown only through `reveal_stream_key` when you ask for it.
  Restream destination keys are stored by DCAST and never shown again.
- **No payment tools and no arbitrary requests:** money movements, API key creation and team access are not
  available through the server; only documented DCAST operations can be called.
- **Deletes need the delete permission** and are marked destructive, so agents ask you to confirm.

Privacy policy: [dcast.pro/privacy](https://dcast.pro/privacy) · Platform security:
[dcast.pro/security](https://dcast.pro/security) · Reporting a vulnerability: [SECURITY.md](SECURITY.md)

## Claude Code plugin

This repository is also a Claude Code plugin marketplace. The `dcast` plugin adds the server and three skills:
running a live broadcast, multistreaming, and publishing a video.

```
/plugin marketplace add dcast-tv/dcast-mcp
/plugin install dcast-mcp@dcast-plugins
```

Or from a shell: `claude plugin marketplace add dcast-tv/dcast-mcp`, then `claude plugin install dcast-mcp@dcast-plugins`.
Then run `/mcp`, choose `dcast` and *Authenticate*. Details: [dcast/README.md](dcast/README.md).

## Repository contents

| Path | What it is |
|---|---|
| `server.json` | The server's entry in the official MCP Registry (`pro.dcast/dcast`) |
| `.claude-plugin/marketplace.json` | Claude Code plugin marketplace |
| `dcast/` | The Claude Code plugin: `.mcp.json`, three skills, its own README |
| `SECURITY.md` | How to report a vulnerability |
| `CHANGELOG.md` | Changes to this repository and the connector |

## Support

- Documentation: [dcast.pro/docs](https://dcast.pro/docs) · AI agents:
  [dcast.pro/docs/ai-agent-video-hosting](https://dcast.pro/docs/ai-agent-video-hosting)
- Questions and problems: [support@dcast.pro](mailto:support@dcast.pro) or an issue in this repository
- Plans and limits: [dcast.pro/pricing](https://dcast.pro/pricing)

## License

MIT, see [LICENSE](LICENSE).
