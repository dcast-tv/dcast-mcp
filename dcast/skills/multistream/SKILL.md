---
name: multistream
description: Send one DCAST stream to several platforms at once (YouTube, Twitch, Facebook, any RTMP server). Use when the user wants to restream or simulcast.
---

# Restream from DCAST

1. Find or create the source stream: `list_streams` or `create_stream`.
2. Collect, for every destination, the platform name and its stream key (and the RTMP URL for `custom`). These keys belong to the user's other platforms; ask the user to paste them, never guess.
3. `create_restream` with `source_stream_id` and the destinations. DCAST stores destination keys and does not show them again.
4. The user broadcasts once to DCAST (see the run-a-live-stream skill); DCAST forwards to every destination. `list_restreams` shows the setups and their destination states.
