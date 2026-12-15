---
name: seedancetv
description: >-
  Generate images, videos, audio, video upscales, voice changes and multi-shot
  edits through the Seedance MCP server (`https://www.seedance.tv/mcp`). Use when the
  user wants to create or edit visual or audio media with Seedance,
  upload local reference files or URLs, estimate credit costs, organize media in
  projects/folders, or assemble clips into a finished video.
---

# Seedance in Codex

Use the connected `seedancetv` MCP server (`https://www.seedance.tv/mcp`) for all remote
generation, quoting, skill lookup, asset management and cloud composition. Do
not hardcode model lists or prompt rules — read them live from the server.

## 1. Discover Models and Live Skills First (Free)

- Call `models_explore(action: "list", type: "image" | "video" | "audio")` to
  inspect available models; use the first model unless the user named one or
  another entry's `purpose` fits better. Use `action: "get"` for parameters,
  durations, aspect ratios and media roles.
- Before writing a model's first prompt, check its `skill` field in
  `models_explore` and read that card with `get_skill({ params: { name } })`.
- For multi-step work (ads, storyboards, multi-shot films, post-production),
  call `get_skill()` with no params to browse the live catalog, then read the
  matching workflow card (and any cited `path`).
- Audio on this server covers speech (`seed-audio-1.0`, `gemini-3.8-flash-tts`) and songs/instrumentals (`suno-v6`), plus `voice_change` for
  re-voicing recordings; browse preset voices with `list_voices`.

## 2. Upload Local Files or Import URLs

- **Local files on disk (default in Codex):** call `media_upload` to get
  presigned PUT URLs, upload each file with `curl -fSL -X PUT` using the
  returned headers, then call `media_confirm` to obtain confirmed `media_id`s.
  Do not call `media_upload_widget` when you can read the file locally.
- **Public web URLs:** call `media_import_url` (HTTPS, up to 100 MB) and pass
  the returned `media_id`. Never pass raw `https://` URLs inside
  `params.medias[].value`, `upscale_video`, or `voice_change`.
- **Previous outputs:** reuse any completed generation `job_id` directly as a
  media `value`, `video_id`, or `audio_id`.
- Only images (PNG/JPEG/WebP), video and audio can be uploaded.

## 3. Quote Credits and Respect Limits

- Check credits with `balance` and price requests with `estimate_image_cost`,
  `estimate_video_cost` or `estimate_audio_cost`. Tell the user the estimated
  credit cost before starting paid runs.
- Every quote returns a `quote_ref`. Submit the exact quoted parameters with
  `params: { "ref": "<quote_ref>" }` (plus any overrides such as `prompt`).
- Up to **12 active jobs** may run concurrently per account (`generate_*_batch`
  accepts 1–12 requests per call).
- If a write or submission times out, do **not** blindly resubmit — inspect
  existing jobs first with `jobs_wait` or `show_generations(only_completed: false)`.

## 4. Poll Every Job to Completion (No Widget in Codex)

Codex does not render interactive MCP Apps widgets, so single-item tools
(`generate_image`, `generate_video`, `generate_audio`, `upscale_video`,
`voice_change`) return async `job_id`s that you must poll yourself:

1. Call `jobs_wait` with the submitted `[{ index, job_id }]` list (groups of
   up to 12) and `timeout_seconds: 15`.
2. While `all_terminal` is `false`, wait `poll_after_seconds` and call
   `jobs_wait` again for the remaining active jobs.
3. Once terminal, share the finished media URLs (and download them into the
   local workspace if the user asked for local files).

## 5. Projects, Canvas Composition and Local Tools

- Call `get_preferences` before the first generation without a destination.
  `auto_create_project` defaults to `false`: omit `folder_id` for standalone
  generation unless the user asks for a project or folder.
- Use `canvas_import_assets` → `canvas_compose` → `canvas_composition_status`
  (`wait_seconds: 25`) → `canvas_open` **only** when assembling clips, images,
  voiceover, BGM or SFX into one edited video (rendering is **0 credits**).
- If a live skill card mentions built-in Agent tools that do not exist on MCP
  (such as frame extraction, audio slicing, or inspecting media), use local
  Codex tools (e.g. `ffmpeg` / `ffprobe` or image viewing) and upload any
  produced media with `media_upload` + `media_confirm`.
