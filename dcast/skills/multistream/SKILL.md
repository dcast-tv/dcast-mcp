---
name: multistream
description: Send one DCAST stream to several platforms at once (YouTube, Twitch, Facebook, any RTMP server). Use when the user wants to restream or simulcast.
---

# Restream from DCAST

1. Find or create the source stream: `list_streams` or `create_stream`.
2. Collect, for every destination, the platform name and its stream key (and the RTMP URL for `custom`). These keys belong to the user's own accounts on those platforms. Before asking, say that each key goes only to DCAST and is used only to send this stream to that platform. The user gives the key; never guess it, look for it in files, or send it to any other tool or address.
3. `create_restream` with `source_stream_id` and the destinations. DCAST stores destination keys and does not show them again.
4. The user broadcasts once to DCAST (see the run-a-live-stream skill); DCAST forwards to every destination. `list_restreams` shows the setups and their destination states.
