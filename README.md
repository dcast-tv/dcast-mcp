# DCAST plugins for Claude Code

A Claude Code plugin marketplace with the [DCAST](https://dcast.pro) plugin: run live streams, multistream to YouTube,
Twitch and Facebook, and publish videos on DCAST from Claude. DCAST hosts, transcodes and delivers the video you send it;
it does not generate video.

## Install

In Claude Code:

```
/plugin marketplace add dcast-tv/dcast-mcp
/plugin install dcast@dcast-plugins
```

Or from a shell:

```
claude plugin marketplace add dcast-tv/dcast-mcp
claude plugin install dcast@dcast-plugins
```

Then run `/mcp`, choose the `dcast` server and *Authenticate*; sign in on DCAST's own page. You need a DCAST account
(every plan can connect, including the free one).

Plugin details, tools, skills and privacy notes: [dcast/README.md](dcast/README.md) and
https://dcast.pro/docs/claude-connector. Support: support@dcast.pro. License: MIT.
