# ffmpeg-stream-pipeline-hardening

An [Agent Skill](https://github.com/anthropics/skills) for diagnosing and hardening ffmpeg-based streaming / transcoding programs — the "it works on my machine but not on the customer's" class of failures that never produce a useful error message.

## What it does

- **Symptom → root-cause map**: from "task stays connecting" to the exact section, in one table
- **RTSP handshake preflight**: sends an OPTIONS probe before ffmpeg, so a TCP-up/RTSP-dead camera fails in seconds instead of hanging forever (the single most valuable section)
- **ffmpeg 8.x option breakage**: `-stimeout` removed, `-rw_timeout` rejected for RTSP, correct `-timeout <us>` usage — plus how to probe which option your build supports
- **Encoder reality check**: benchmark each encoder with a real tiny encode instead of trusting `ffmpeg -encoders`; auto-degrade NVENC → QSV → AMF → libx264 with the reason visible to users
- **One input, many outputs**: one ffmpeg process feeding FLV + HLS from a single camera connection
- **Leak cleanup with safety bounds**: kill the process tree, clean orphans by registry, never kill another program's ffmpeg or Chrome (PID recycling + kind whitelist + unique markers)
- **No-device self-check design**: static command-line assertions + a dummy TCP service + optional real-source env var, all green without a camera
- **Desktop exe startup chain**: run the backend in-process instead of re-spawning the onefile exe; port precheck + attach + disconnect self-healing
- **Latency, measured not guessed**: same-frame drawtext comparison, three baselines (direct / FLV / HLS), HLS segment math — and when to switch to HTTP-FLV to get under 1s

## Why

ffmpeg streaming bugs are rarely in the ffmpeg command itself. They live in the seams: a camera whose session slots are full, a driver that lists NVENC but cannot use it, two processes fighting over one camera, a backend that never became ready, an `asyncio.CancelledError` that turns a clean shutdown into HTTP 500. Each of these was hit in production and encoded here with the exact log line and the exact fix — so the agent stops guessing and starts checking.

## Install

```bash
npx skills add mskillforge/ffmpeg-stream-pipeline-hardening
```

Or copy the `ffmpeg-stream-pipeline-hardening/` folder into your agent's skills directory:

- Claude Code / OpenCode: `~/.claude/skills/` (project: `.claude/skills/`)
- Codex CLI and other agents: your agent's skills folder

## Usage

Just ask your agent:

> "The stream task says connecting forever and never shows a frame"
> "RTSP reports Unrecognized option stimeout, how do I fix it"
> "The camera stays busy after I close the app"
> "Latency is 7 seconds, is it the hardware encoder?"
> "Build me a self-check script that passes without a real camera"

## Buy & Support

Free and open source. If this skill saves you one night of RTSP/encoder debugging, grab the paid edition on Ko-fi — same skill, and it funds ongoing development:

**[Get FFmpeg Streaming Doctor — $12](https://ko-fi.com/s/540df82ec1)** · or all 3 engineering skills in the **[Bundle — $29](https://ko-fi.com/s/b59be60d0c)** (save $4 vs buying separately).

## License

MIT — see [LICENSE](LICENSE).
