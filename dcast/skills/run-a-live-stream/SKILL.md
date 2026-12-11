---
name: run-a-live-stream
description: Set up and run a live broadcast on DCAST - create the stream card, give the encoder settings (a software or hardware encoder, or the browser), check the signal, start and end the broadcast. Use when the user wants to go live, stream an event or get RTMP/SRT/WHIP settings.
---

# Run a stream on DCAST

1. `create_stream` with a title. Ask which encoder the user has: a software or hardware encoder -> `RTMP` (default) or `SRT` for unstable networks; a browser with no software -> `WEBRTC`.
2. Give the ingest server address from the result. The stream key is hidden on purpose: call `reveal_stream_key` only after the user asks for the key, and remind them that anyone with the key can broadcast to their stream.
3. When the user says the encoder is running, call `get_stream_status` and check `hasSignal`. No signal after ~30 s: check server address, key, and that the encoder is actually started.
4. Signal present -> `start_stream`: viewers now get the broadcast in several qualities. Share `playback` links from `get_stream`.
5. At the end -> `end_stream`. Recording is on by default (`recording: false` keeps nothing): the broadcast is kept on the stream card, not as a separate video, so `list_videos` does not show it. `dcast_read_operation` `get_streams_id_recording_qualities` returns it with a download link per quality; repeat broadcasts of one card join one recording.

Never call `delete_stream` unless the user asks to delete the card.
