---
name: publish-a-video
description: Put a video on DCAST - import it from a link or create an upload link, follow processing, set title/visibility and get the embed code. Use when the user wants to upload, host, publish or embed a video.
---

# Publish a video on DCAST

1. The file is already online (direct file link): `import_video_from_url`, then poll `get_import_status` until it names the created video.
   The file is on the user's computer: `create_video_upload` and give the user `upload.url` with its method (PUT). The bytes go straight to DCAST, not through Claude.
2. Follow processing with `get_video_status` (upload -> processing -> thumbnails). Do not poll more often than every 10 seconds.
3. `update_video` for title, description and visibility (`PUBLIC`, `LINK_ONLY`, `PRIVATE`).
4. `get_video_embed_code` for a website iframe, or share `playback` links from `get_video`.

Only call `delete_video` when the user explicitly asks; deletion cannot be undone.
