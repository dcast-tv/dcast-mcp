# DCAST for Claude

Run live streams, multistream to YouTube, Twitch and Facebook, and publish videos on [DCAST](https://dcast.pro) from Claude.
DCAST hosts, transcodes and delivers the video you send it; it does not generate video.

This plugin connects Claude to your own DCAST account through the DCAST remote MCP connector and adds three skills that
walk Claude through the usual jobs: running a live broadcast, multistreaming, and publishing a video.

## Install

This package is published through plugin directories. The server alone connects to any agent by its URL,
`https://api.dcast.pro/mcp`; setup for each agent: [README](../README.md#connect-your-agent).

## What you need

- A DCAST account at [dcast.pro](https://dcast.pro). Every plan can connect, including the free one. What you can do is
  limited by your plan exactly as on the website and in the API: storage, streaming hours and features follow your plan.
  Ask Claude "how much storage do I have left?" to see the allowance (`get_storage_quota`).
- Claude (claude.ai, Desktop, mobile or Claude Code).

## Connect

- **Claude apps** (claude.ai, Desktop, mobile): install the plugin or add the DCAST connector from the directory, then
  sign in on DCAST's own page: enter your DCAST e-mail, sign in on the DCAST site your account belongs to, and choose
  the access you grant per area (streams, videos, restreams, rooms, playlists, analytics and more; read, operate or
  manage). Claude sees nothing outside the areas you allow, and asks you to confirm anything that changes or deletes data.
- **Claude Code**: `claude mcp add --transport http dcast https://api.dcast.pro/mcp`, then run `/mcp`, choose `dcast`
  and *Authenticate*; the DCAST sign-in page opens in your browser. No client ID or secret is needed.
  Alternatively, use a DCAST Partner API key that you create in your DCAST account under API keys:
  `claude mcp add --transport http dcast https://api.dcast.pro/mcp --header "Authorization: Bearer <your key>"`.
  Do not paste the key into a chat. The key's own access level (read only, standard, full) applies.

To try the import without a file of your own, ask Claude: "Import https://dcast.tv/samples/dcast-sample.mp4 as a video called Review import and give me the embed code when it is ready." (a short public sample, an 18 MB MP4 served by DCAST with range support).

To disconnect, disable the key named "Claude connector (OAuth)" in your DCAST API keys; Claude then gets no further access.

## Skills

| Skill | What it does |
|---|---|
| `run-a-live-stream` | creates a stream card, gives the settings for a software or hardware encoder (RTMP, SRT) or the browser (WHIP), checks the signal, starts and ends the broadcast |
| `multistream` | forwards one DCAST stream to YouTube, Twitch, Facebook or any RTMP server |
| `publish-a-video` | imports a video from a link or creates an upload link, follows processing, sets title and visibility, gives the embed code |

## Tools

51 tools, each with a title and a read-only or destructive annotation.

Read (run without confirmation): `get_account`, `list_videos`, `get_video`, `get_video_status`, `get_import_status`,
`get_video_embed_code`, `get_stream_embed_codes`, `get_embed_domains`, `list_streams`, `get_stream`, `get_stream_status`,
`reveal_stream_key`, `get_account_analytics`, `get_storage_quota`, `list_restreams`, `list_rooms`, `get_room`,
`list_playlists`, `get_playlist`, `get_site_access_status`, `get_paid_tier_status`.

Create or start (add data): `import_video_from_url`, `create_video_upload`, `create_stream`, `start_stream`,
`create_restream`, `create_room`, `start_room`, `create_playlist`, `add_item_to_playlist`, `ask_site_access`,
`ask_paid_tier`. The two `ask_` tools only send a request to the account owner, who approves it on a DCAST page; nothing
is created or charged until the owner allows it.

Change or end (always confirmed): `update_video`, `update_stream`, `set_embed_domains`, `end_stream`, `update_room`,
`end_room`, `update_playlist`, `remove_item_from_playlist`.

Delete (always confirmed, needs the delete access): `delete_video`, `delete_stream`, `delete_room`, `delete_playlist`.

Everything else in the DCAST Partner API (rooms, playlists, webhooks, booking, analytics, site and domains and more) is
reached with discovery tools: `dcast_find_operation` finds an operation by what you want to do,
`dcast_describe_operation` shows its exact request from DCAST's own API document, and one calling tool per kind of
access makes the call after checking the arguments against that document: `dcast_read_operation` (read only),
`dcast_call_operation` (create or change, confirmed) and `dcast_delete_operation` (delete, confirmed, needs the delete
access). `dcast_search_docs` returns DCAST's published documentation word for word, and `dcast_get_recipe` returns
step-by-step recipes for common jobs (put a stream and chat on a website, a private broadcast, restream, sell access,
a video website with a paid subscription, upload or import a video, webhooks and status polling); the same twelve
recipes are also offered as MCP prompts and resources. Money movements, API key creation, team access and viewer-side
actions are not available through the connector; manage them in the DCAST dashboard.

Stream keys are hidden in every answer; Claude shows one only through `reveal_stream_key` when you ask for it. There are
no payment tools and no tool that sends an arbitrary request: only documented DCAST operations can be described or called.

## What this plugin runs and sends

- It runs no local code, hooks or scripts. It contains three skill files and one remote MCP server entry (`.mcp.json`)
  pointing at `https://api.dcast.pro/mcp`.
- One-time setup, only for a website that must call DCAST from its own server: Claude shows you the DCAST site connector
  command and runs it in the website's project folder only after you say yes. The command downloads the fixed version
  `https://api.dcast.pro/api/v1/agent/site-connect-1.0.0.mjs` and checks its SHA-256
  `6c9f1dc112426c5e7c67ddb311119e1d1a5422bf370547cff044fb23c0a5b2ea` (`sha256sum -c`, on macOS `shasum -a 256 -c`)
  before `node` runs it. Nothing is downloaded or run in any other case, and never from a hook.
  The key it sets up is a DCAST key for that one website: after you click Allow, DCAST (`api.dcast.pro`) issues it to the
  connector, which writes it to `.env.local` in that project and adds the file to `.gitignore`. The command Claude shows
  sends it to nobody else, and the key does not pass through the conversation.
- To restream, DCAST needs the stream key of each platform you choose (for example YouTube). You give that key yourself;
  Claude passes it only to DCAST (`create_restream`), and DCAST uses it only to send your stream to that platform.
- When Claude calls a tool, the tool's arguments (for example a video title or a stream id) and your access token are sent
  to `https://api.dcast.pro/mcp`, which passes them to the DCAST Partner API. Nothing else from your conversation is sent.
- Video files are never sent through Claude: an upload goes from your computer straight to the upload link DCAST gives,
  and an import is downloaded by DCAST from the link you provide.

## Recording and the people in it

- A live broadcast is kept as a recording on its stream card unless recording is off for that card, and a room host can
  record a meeting. Everyone who watches a broadcast sees the people on camera in it.
- While a room is broadcast, everyone in it sees an On Air label. DCAST does not yet show room participants that a
  recording is running.
- So before `start_stream`, `start_room` or turning a room's recording on, Claude reminds you that the broadcast or
  meeting is recorded and that you must tell your guests and room participants first.
- Viewers are not recorded.

## Privacy Policy

DCAST's privacy policy: [https://dcast.pro/privacy](https://dcast.pro/privacy).
Your conversation with Claude is handled by Anthropic under its own privacy policy.

## Support

[support@dcast.pro](mailto:support@dcast.pro) · Partner API reference: [https://dcast.pro/docs](https://dcast.pro/docs)

## License

MIT, see [LICENSE](LICENSE).
