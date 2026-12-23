---
name: seedancetv
description: >-
  Generate images, videos, audio, video upscales, voice changes and multi-shot
  edits, or run remote cloud Linux sandbox processing (`sandbox_exec`), through
  the Seedance MCP server (`https://www.seedance.tv/mcp`). Use when the user
  wants to create or edit visual or audio media with Seedance, upload local
  media or deliverable files or URLs, estimate credit costs, organize media in
  projects/folders, or assemble clips into a finished video.
---

# Seedance in Codex

Use the connected `seedancetv` MCP server (`https://www.seedance.tv/mcp`) for
all remote generation, quoting, skill lookup, asset management, and cloud
sandbox processing & multi-shot video editing. Do not hardcode model lists or
prompt rules — read them live from the server.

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

- **Local media files (image / video / audio, default in Codex):** call
  `media_upload` to get presigned PUT URLs, upload each file with
  `curl -fSL -X PUT` using the returned headers, then call `media_confirm` to
  obtain confirmed `media_id`s usable as generation inputs. No artificial
  file-size cap is enforced. Do not call `media_upload_widget` when you can
  read the file locally.
- **General deliverable files (`pdf`, `zip`, `tar`, `docx`, `csv`, code files,
  and other whitelisted extensions):** use the same direct flow —
  `media_upload` → `curl -fSL -X PUT` → `media_confirm(type: "file")` (or omit
  `type` to infer from `media_id`) — to obtain a permanent download URL.
  General files **cannot** be used as generation inputs, and
  `media_upload_widget` does not accept them.
- **Public web URLs:** call `media_import_url` (HTTPS, up to 100 MB,
  image/video/audio) and pass the returned `media_id`. Never pass raw
  `https://` URLs inside `params.medias[].value`, `upscale_video`, or
  `voice_change`.
- **Previous outputs:** reuse any completed generation `job_id` directly as a
  media `value`, `video_id`, or `audio_id`.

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

## 5. Cloud Linux Sandbox (`sandbox_exec`)

- **Remote, not local:** `sandbox_exec` runs shell commands in a remote Seedance
  cloud Linux sandbox — **not** the user's machine or Codex's local shell.
  Never use it to inspect a local repository, install desktop software, or
  operate on local user files (use Codex's own local tools for local files).
- **Preinstalled toolchain:** `ffmpeg`/`ffprobe`, `ImageMagick`, `sox`,
  `python3` (`Pillow`, `faster-whisper`), `node`/`npm`/`npx`, `sharp-cli`,
  `Playwright` with headless Chromium, caption fonts (`Metropolis`,
  `Montserrat`), `zip`/`unzip`, `git`, `curl`, and `jq`.
- **When to use it:**
  - Use `sandbox_exec` for remote multi-shot video editing and post-production
    (FFmpeg concat, transitions, trim, transcode, overlay, voiceover/BGM/SFX
    mixing, caption burn-in), frame extraction, Python scripting, and packaging
    deliverable archives not covered by dedicated MCP tools.
  - Workspace files in `/home/user` survive idle stops (idle-stops after 5 min;
    snapshot kept for 24 hours). Processes and RAM do not persist. If a result
    returns `sandbox_created: true`, re-`curl` any missing inputs.
- **File transfer & visual inspection:**
  - **In:** `curl` confirmed upload URLs or generation result URLs inside the
    sandbox.
  - **Out:** call `media_upload` **before** running the producing command,
    append `curl -f -X PUT -H 'Content-Type: <content_type>' --upload-file <file> '<upload_url>'`
    to that same command so the output uploads before exit, and call
    `media_confirm` only after HTTP 200. (Client upload tools cannot read
    sandbox paths.)
  - **Inspect frames:** pass `image_paths` (up to 10 PNG/JPEG/WebP files under
    `/home/user`, ≤512 KiB total) on a foreground command or completed `job_id`
    poll to return images natively to the model without uploading.
- **Execution, recovery & billing:**
  - Sync wait caps at `timeout_seconds` (default 20s, max 22s); commands still
    running automatically continue in the background and return `job_id`.
  - For long renders, installs, or transcription, pass `background: true` and
    poll with `sandbox_exec(job_id: ...)` (`tail_lines` / `kill: true`; up to
    60 minutes). Never detach manually with `nohup`, `setsid`, or shell `&`.
  - Billed at **0.15 credits/min** while open (rounded to whole credits on
    stop; runs under 4 minutes round to **0 credits**).
  - Ask the user before calling `recover_sandbox_id` (stops hung processes
    while retaining `/home/user`; not a retry) or `restart: true` (wipes
    `/home/user` and starts clean).

## 6. Projects, Multi-Shot Editing and Local Tools

- Call `get_preferences` before the first generation without a destination.
  `auto_create_project` defaults to `false`: omit `folder_id` for standalone
  generation unless the user asks for a project or folder.
- For multi-shot video editing and post-production (assembling clips, images,
  voiceover, BGM or SFX into one finished video), run FFmpeg in `sandbox_exec`
  for remote assets — or use local Codex `ffmpeg` for local files — and deliver
  produced files via `media_upload` + `media_confirm`.
- If a live skill card mentions built-in Agent tools that do not exist on MCP
  (such as frame extraction, audio slicing, or inspecting media), use
  `sandbox_exec` for remote assets or local Codex tools (e.g. `ffmpeg` /
  `ffprobe` or image viewing) for local files, and upload any produced files
  with `media_upload` + `media_confirm`.
