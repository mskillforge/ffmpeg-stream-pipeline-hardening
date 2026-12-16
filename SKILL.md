---
name: ffmpeg-stream-pipeline-hardening
description: Diagnose and harden ffmpeg-based streaming / transcoding / live programs (RTSP / RTMP / RTMPS / file → HLS / HTTP-FLV / WebRTC), including the startup chain of "GUI + embedded backend" desktop apps. Use when the user says the stream conversion program does not work, a task stays "connecting" and never produces a frame, a stream cannot be pulled, RTSP will not connect, ffmpeg reports "Unrecognized option 'stimeout'", hardware encoding does not kick in on a machine with a GPU, the GPU driver is too old for NVENC, ffmpeg keeps running after the task is closed, orphan processes hold the camera, it works on one machine but not another, double-clicking the exe shows "connection failed / HTTPConnectionPool / Max retries exceeded", the backend service is not ready, port 8000 is occupied, every action on a pixel-streaming page returns 404, creating a session returns only "Internal Server Error", headless Chrome processes are left behind, _MEI directories pile up in Temp, or the user asks how to build a multi-hardware compatibility self-check. Covers ffmpeg 8.x option breakage, encoders that must be benchmarked rather than listed, RTSP handshake-level preflight, process and temp-directory cleanup with safety boundaries, in-process backend threads instead of re-spawning the onefile exe, port precheck and disconnect self-healing, asyncio.CancelledError turning endpoints into HTTP 500, and a ready-to-use end-to-end self-check script design (including a fallback when ffmpeg cannot host a local RTSP server).
license: MIT
version: 1.0.0
metadata:
  category: streaming-pipeline
---

# Diagnosing and Hardening ffmpeg Streaming / Transcoding Programs

Applicable scene: "the program does not work on this machine", with vague symptoms —
a task produces no picture, a status spinner never stops, the camera stays busy after
the app is closed. Below is a main thread from *symptom* to *root cause*, plus a reusable
hardening checklist.

---

## 1. Match symptoms to root causes (start here)

| Symptom | Most likely root cause | Section |
|---|---|---|
| Task fails immediately; log shows `Unrecognized option 'stimeout'` | ffmpeg 7.x/8.x removed the RTSP demuxer's `-stimeout` | §2 |
| Task stays "connecting", never shows a frame; log stops at `Successfully connected to <camera-ip> port 554` | Device TCP is up but RTSP does not answer (concurrent sessions full / device wedged); ffmpeg-side timeouts are unreliable | §3 |
| Reports "cannot connect" but the device is clearly on | Port/address/firewall, or the preflight misread a *timeout* as a *refusal* | §3 |
| There is a discrete GPU but software encoding is used; or the log claims nvenc was chosen but the task fails | Encoder was "listed" not "benchmarked"; an old driver still lists `h264_nvenc` | §4 |
| FLV works but HLS fails (or vice versa); log shows `Failed reading RTSP data` | Two ffmpeg processes are pulling the same camera; the device's concurrent-session limit was hit | §5 |
| Field report: "latency 7–8 seconds", suspected hardware encoding | HLS segment buffering (2s × 3 segments minimum), unrelated to encoding | §10 |
| App closed but the camera is still busy / ffmpeg still running | Only the parent process was terminated, or the shutdown path never stopped the task | §6 |
| During a live stream `fps=0 frame=0` never changes | stderr is split only on `\n`, while ffmpeg refreshes progress with `\r` | §7 |

**The first move is always: make the program expose its real error.**
Many "does not work" cases are actually "started, failed, and the API/UI reported success
anyway". Confirm whether the `start()` return value is checked, and whether an immediate
process exit is caught and returned to the user.

---

## 2. ffmpeg version breakage: RTSP timeout options

| Option | Nature | Measured on ffmpeg 8.1.2 |
|---|---|---|
| `-stimeout` | Old RTSP demuxer option | **Removed** — reports `Unrecognized option 'stimeout'`; the process never starts |
| `-rw_timeout` | Read/write timeout (AVFormatContext level) | **Rejected for RTSP input**: `Option rw_timeout not found. Error opening input file ...`; **works fine for http/rtmp/udp inputs** |
| `-timeout` | RTSP demuxer socket I/O timeout (microseconds) | **Correct for RTSP**, also applies during handshake; verified producing a stream from a 1920×1080 Hikvision camera |

**Conclusion (write it down)**: for RTSP input use `-rtsp_transport tcp -timeout <us>`;
older ffmpeg (4.x/5.x) calls it `-stimeout` — let capability probing decide the option name.
`-rw_timeout` is for http/rtmp/udp only and must **never** be applied to RTSP.

> Trap: we once wrote "`-timeout` makes Hikvision handshakes fail" into the conclusions,
> then found that camera was half-dead (TCP up, RTSP silent); a power-cycle fixed it.
> **When a device is "reachable but produces no stream", suspect the device first —
> do not rush to blame the options.**
> Another trap: a local file source passing all checks does not prove RTSP works —
> ffmpeg only assembles this option on the RTSP branch. Self-tests must run once against
> a real camera to count.

> To probe which option this build supports: run once against an address that is
> guaranteed unreachable. `Unrecognized option` / `Option not found` means unsupported;
> a connection failure means supported.

---

## 3. RTSP handshake-level preflight (the single most important section)

### The nature of the problem

Measured: with `-rw_timeout 15000000` (15s), against a device that accepts TCP but never
answers RTSP, ffmpeg was still alive after 45 seconds and the log contained only:

```
[tcp @ ...] Starting connection attempt to <camera-ip> port 554
[tcp @ ...] Successfully connected to <camera-ip> port 554
<nothing after that>
```

What the user sees is "the task keeps saying connecting". This trap is subtle: **the TCP
probe succeeds**, so a pure TCP preflight lets it through, and then ffmpeg hangs forever.

> What kind of device does this: an IP camera whose concurrent session slots are all
> taken (another app / the previous task / an NVR), a device just powered on that has not
> started streaming yet, or an address that was mistakenly set to an HTTP port.

### The fix: send an OPTIONS probe from the app itself

**Before** launching ffmpeg, connect with a socket, send one RTSP `OPTIONS`, wait briefly,
and check whether anything comes back:

```
OPTIONS <full rtsp url> RTSP/1.0\r\n
CSeq: 1\r\n
User-Agent: <your app name>\r\n\r\n
```

How to read the reply:

| Reply | Conclusion |
|---|---|
| `RTSP/1.0 200 ...` | Alive — allow through |
| `RTSP/1.0 401 / 403 ...` | Alive (just needs auth) — allow through, **do not** treat as failure |
| Nothing at all (timeout) | **Failure**: report "device connected but does not answer RTSP requests" + common causes |
| TCP `ConnectionRefusedError` | **Failure**: report "cannot connect" + a checklist |
| TCP connection timeout | **Allow through** (an ambiguous signal — may be blocked by local security software); hand it to ffmpeg |

The error text should list the three things the user can actually act on, e.g.:

1. The camera's concurrent connection limit is full — disconnect other stream readers, or power-cycle the camera and wait 1–2 minutes;
2. The port is open but the service is not ready yet (device just powered on, not streaming);
3. That address is not an RTSP service (an HTTP port was entered by mistake).

**Key detail**: a preflight timeout is an *ambiguous* signal — "allow on timeout, block only
on deterministic refusal". Treating a timeout as a refusal kills healthy devices, especially
ports that were once blocked by local security software.

### Backstop

Even after the preflight allows it, the stream can genuinely wedge → add a **stall detector**:
if the process is alive but has produced no frame N seconds after start (default 40s),
judge the pull as stuck and force a reconnect (with increasing backoff).

---

## 4. Encoders must be benchmarked, not "listed"

Seeing `h264_nvenc` in `ffmpeg -encoders` **does not mean this machine can use it**.
With an old driver it reports:

```
Driver does not support the required nvenc API version. Required: 13.1 Found: 13.0
```

The correct approach: **really run a tiny encode for each candidate**
(`-f lavfi -i color=... -frames:v 3 -f null -`), decide availability by exit code, and
translate the failure into plain language:

| Output keyword | Human-readable cause |
|---|---|
| `driver does not support` / `minimum required nvidia driver` | GPU driver too old (needs driver ≥ x) |
| `cannot load nvcuda` / `no capable devices` | No usable GPU detected |
| `unknown encoder` / `encoder not found` | This ffmpeg build does not include that encoder |
| `DLL ... failed to open` | Missing runtime library (e.g. AMD's `amfrt64.dll`) |

**Cache the probe result** (invalidated by ffmpeg path + size + mtime), otherwise every
startup burns tens of seconds for nothing.

**Degradation chain**: `auto` → NVENC > QSV > AMF > libx264. When an encoder the user
explicitly chose is unavailable, **degrade instead of erroring out**, and write the reason
into the task log and status field (the user should be able to see "why the GPU was not used").

**By the way**: if the source is already H.264, the best answer in `auto` mode is
**`-c:v copy` stream-copy direct push** (almost no CPU, lowest latency); only fall back to
re-encoding when the container is incompatible (e.g. H.265 into FLV).

---

## 5. One process, one input connection, multiple outputs

**Do not** start two ffmpeg processes to pull the same RTSP address for FLV and HLS
separately. IP cameras commonly limit concurrent sessions, so one will succeed and the
other be rejected; and the same source is encoded twice, doubling CPU.

Correct structure (one command):

```
ffmpeg <input options> -i <source> -y \
  -map 0:v:0 -map 0:a:0? <encoding options> -f flv -flvflags no_duration_filesize pipe:1 \
  -map 0:v:0 -map 0:a:0? <encoding options> -f hls -hls_time 2 ... /path/index.m3u8
```

The `?` in `-map 0:a:0?` means "no error if there is no audio" — important, since many
cameras have no audio track.

---

## 6. Process-leak cleanup (the safety boundary is the point)

Three must-check points:

1. **Normal stop**: do not just call `proc.terminate()`. Kill the **process tree**
   (Windows `taskkill /F /T /PID`), otherwise file handles and the camera are not released.
2. **Shutting down the service**: there must be a `stop_all()` and it must be **actually
   called** on the shutdown path. Common bug: calling a non-existent `stop_all()`, silently
   swallowed by `except`, leaving orphans after shutdown.
3. **After a crash / force-kill**: fall back to a **registry + clean-on-start** scheme.
   - Maintain `data/ffmpeg_pids.json` (PID, taskId, start time);
   - On startup check each entry: kill only if still alive **and the process name is really ffmpeg**;
   - **PIDs get recycled by the OS**, so the "verify process name" step cannot be skipped;
   - Never kill some other program's ffmpeg on the user's machine.

**A natural safety net**: if the child's stdin is a pipe created by the parent, the parent's
death closes the write end → the child reads EOF → **ffmpeg exits by itself**. This blocks
most "crash leaves orphan" cases. Note it also breaks tests that construct an orphan, so
for cleanup tests you must start processes and write the registry by hand.

### Do not clean up ffmpeg only — child process types multiply

Whenever the app also launches other heavy processes (e.g. pixel-streaming headless Chrome:
8 processes, several hundred MB), cleanup must cover them too. Add a `kind` field to the
registry and map it to allowed process names at cleanup time:

```python
_ALLOWED_NAMES = {"ffmpeg": ("ffmpeg",), "chrome": ("chrome",)}
# info["kind"] -> allowed names; name mismatch = PID was recycled -> skip, do not kill
```

⚠️ **Deciding "is this our leftover" needs a unique marker**. Measured on a real machine:
an apparently unique flag like `--remote-debugging-port` is not reliable (other automation
tools use it too). Only a self-generated `--user-data-dir=*ps_chrome_*` is trustworthy.
The same applies to temp directories: clean by a unique file marker.

Another easy-to-miss bug: **the cleanup function returns early when "not started yet"**.
E.g. `session.stop()` written as `if not self._running: return` — a half-finished startup
leaves `_running` False, so the child processes already started are never collected.
Cleanup/finalization paths must run **unconditionally**.

---

## 7. Other high-frequency traps

- **Progress lines unreadable**: ffmpeg refreshes progress with `\r`; split stderr on
  `[\r\n]`, otherwise `fps`/`frame` stay 0. Also **read to EOF** — the real error is still
  in the pipe at the moment the process exits.
- **When debugging, redirect to a file, not a pipe**: pipe output is buffered, and killing
  the process loses the log — you will see the false impression of "nothing was output".
- **False success**: `start()` returns and the code reports "started" without checking.
  Watch whether the process exits immediately; if it does, capture raw stderr and return it
  with the result. A state with no frames but no exit should be reported as
  **`starting` (connecting)** — neither "running" nor failed (a camera handshake may take
  a dozen seconds).
- **`testsrc`/`lavfi` test sources + `-re`**: file input needs `-re` to push at the original
  frame rate, otherwise it "teleports" and floods the HLS list. To build a "long-lived"
  local task, generate a **long-duration, low-frame-rate** video file (under `-re` the
  process lives as long as the file), far more reliable than wrestling with a network source.
- **`asyncio.CancelledError` not caught → HTTP 500** (hit twice): in Python 3.8+ it
  inherits from `BaseException`, so `except Exception` **does not catch it**. Typical scene:
  a cleanup coroutine does `task.cancel()` then `await task` under `except Exception: pass`;
  CancelledError sails through to FastAPI and the user only sees `Internal Server Error`,
  with the truth in the log. Finalization/stop paths must explicitly catch
  `asyncio.CancelledError`, and use `except BaseException` where necessary.
- **Do not dump raw exception chains onto the user**: `requests`' 
  `Max retries exceeded with url: /api/tasks (Caused by NewConnectionError(...))` means
  nothing in a UI. Translate uniformly in the API client to
  "cannot reach the local service (127.0.0.1:8000); it may not be running or may have exited".
- **Cross-run appended logs grow forever**: on startup truncate above a threshold
  (e.g. keep only the last 512KB when >5MB).
- **Temp directories pile up**: PyInstaller onefile's `%TEMP%\_MEI*`, headless Chrome's
  profile dirs — both survive force-kills. Cleanup patterns in the next section.

---

## 8. Verification script design (all green without a real device)

Write a one-shot self-check script in the style of `verify_convert.py` covering:

| Case | How | Assertion |
|---|---|---|
| A No GPU / forced software | File source + explicit `libx264` | Frames produced, encoder == libx264 |
| B GPU unavailable → auto degrade | Request `nvenc` (on a machine where it is genuinely unavailable) | Still running, encoder degraded to libx264, reason visible |
| C Auto mode stream-copy | File source + `auto` | Encoder == copy, HLS segments produced + playlist 200 + FLV has bytes |
| D0 RTSP options correct | **Import the runner directly and assert on the constructed command line** | No `-stimeout`, **no `-rw_timeout`**, has `-timeout <number>`, `-i` appears exactly once, and contains both `-f flv` and `-f hls` |
| D1 Real source | Optional (URL via env var); if unavailable **SKIP rather than FAIL** | Frames produced, HLS segments produced |
| E Bad input | ① A port that deterministically refuses ② **a dummy TCP service that accepts but never answers** | Both fail fast (<30s) with readable errors |
| F Leak cleanup | ① Normal stop ② force-kill the parent ③ **start ffmpeg by hand + write the registry → restart should clean** ④ put a non-ffmpeg PID in the registry → **must skip, not kill** | Leaks == 0; decoy process alive |

### Important: ffmpeg 8.x **cannot** act as a local RTSP server

`-rtsp_flags listen` is a **demuxer** option. Writing it on the output side
(`-f rtsp -rtsp_flags listen ...`) is **silently ignored** — the process stays alive, the
log looks normal, but `netstat` shows **no listening port** and clients only time out.
`ffmpeg -h muxer=rtsp` does not list `rtsp_flags` at all — verify it yourself.

So "stand up a local RTSP source" is a dead end. Alternatives:

1. **Statically assert** the command line the program constructs (covers most "options
   correctness" needs, fully deterministic);
2. Use a **dummy TCP service** (accept, then never read or answer, a dozen lines) to verify
   the "connected but silent" fast-fail path;
3. Pass a real source optionally via env var, and mark a clear SKIP when unavailable.

### Script engineering habits

- Use `ok=None` for SKIP and **exclude it from the failure count** (otherwise an
  environment without devices can never go green).
- Structure with `section()` markers, `step(name, ok, detail)` checkpoints, and a final
  PASS/FAIL/SKIP summary plus a list of failed items.
- Prefer scripts that **do no file deletion** (some enterprise endpoint-security products
  intercept deletion and abort the script); finalization should only kill processes the
  script itself started.

---

## 9. Desktop packaging: the one-click exe startup chain (most overlooked, worst consequences)

If the app is "GUI + embedded backend" packaged with PyInstaller **onefile**, **do not** let
the GUI run `subprocess.Popen([sys.executable, "--server"])` to launch the backend. Typical
user report:

```
Connection failed: HTTPConnectionPool(host='127.0.0.1', port=8000):
Max retries exceeded with url: /api/tasks (Caused by NewConnectionError(...))
```

### Why this path rots

A onefile exe unpacks the whole bundle into `%TEMP%\_MEIxxxx` on every start. Spawning
itself once more means **unpacking 100MB again**: a dozen extra seconds, doubled temp
directories, and a second chance for endpoint security (enterprise EDR / Defender and the
like) to intercept it. Once intercepted or bound-to-port fails, the child
**exits silently with not a word in the log**, and the user only sees "connection failed".

### Correct approach: run the backend in a thread inside the GUI process

```python
import uvicorn
cfg = uvicorn.Config(app, host=host, port=port, log_level="warning",
                     log_config=None, access_log=False)
server = uvicorn.Server(cfg)
server.run()          # inside a threading.Thread(daemon=True)
# stop: server.should_exit = True, then join
```

uvicorn is safe in a non-main thread: its `capture_signals()` checks the thread and skips
signal registration there (verified on uvicorn 0.49). Gains: **ready in 0.5–1.2s**, no
orphan processes, the service dies with the GUI, and exceptions surface as real tracebacks
instead of a blank page.

### The startup chain also needs these three things

1. **Port precheck + attach**: before starting, probe whether the port already hosts **our
   own service** (only treat `GET /api/system/info` returning our own format as a hit).
   Hit → attach to it, do not start another; no hit but port occupied (bind test fails) →
   say plainly "who occupies the port / what to do", do not sit on "starting".
2. **Disconnect self-healing**: a `server_online` flag **set to True and never reset** is a
   classic bug — the backend dies and the UI is pinned forever to that red line, with
   restarting the app as the only fix. Needed: health-check failure → decide whether the
   backend is really dead → auto-reconnect (limited retries) + a persistent "Restart service"
   button in the status bar.
3. **Explicit log location**: every failure message must include the log path, or the user
   has no starting point.

### Other packaging traps

- **Onefile is two processes** (bootloader + real app); asserting "process count == 1" is
  a false negative — 2 is normal. To see whether a second set was spawned for the backend,
  check whether the count becomes 4.
- **Always take a baseline before starting**, otherwise instances the user already has open
  are counted in.
- `tasklist /FO CSV` output is **GBK**; `grep 中文` in Git Bash will not match — either
  decode with Python as `gbk`, or match by PID.
- During debugging **check the log file size first**: 0 bytes means the process never got
  as far as writing a log.

### Generic temp-directory cleanup (only our own)

1. **Unique marker**: only files unique to our own output count. E.g. a PyInstaller dir
   must contain `assets/ffmpeg.blob` (so another program's PyInstaller dir is not deleted).
2. **Age threshold**: only handle dirs old enough (e.g. >6 hours); a running one never qualifies.
3. **Rename guard**: `os.rename` first, then `rmtree`; if the rename fails (in use), skip.
   — this guard is **not reliable**: a dir locked by endpoint security may fail even
   `os.listdir` with `WinError 5 Access denied`; the correct behavior then is **skip, not
   abort with an error**.

---

## 10. Latency diagnosis: measure first, don't blame hardware encoding

### Conclusion up front

When the field reports "latency 7–8 seconds", **nine times out of ten it is not encoding**.
Evidence: `-c:v copy` stream-copy direct push has almost the same latency as re-encoding
(the difference is tens of milliseconds); second-level latency can only come from
**protocol buffering** or **the camera itself**.

### Three-step localization (a conclusion in 10 minutes)

1. **Same-frame comparison** (the key trick — no stopwatch or high-speed camera needed):
   burn the local time into the frame with drawtext and compare it, in the same frame, with
   the time the camera burned into its own image — the difference is end-to-end latency
   (including camera clock skew).
   ```bash
   ffmpeg -i <source> -frames:v 1 -vf "drawtext=fontfile='C\:/Windows/Fonts/arial.ttf':\
   text='%{localtime}':x=20:y=h-60:fontsize=40:fontcolor=yellow:box=1:boxcolor=black" out.jpg
   ```
   Note the drive colon in fontfile must be written `C\:`, or filter parsing fails.
2. **Measure three baselines**: direct RTSP (`-rtsp_transport tcp`) / our FLV / our HLS.
   - FLV ≈ direct → the pipeline is fine, the issue is the playback protocol;
   - HLS is N seconds slower than direct → N is segment buffering; tune below.
3. **Read `#EXTINF` in the m3u8** — that is the real segment duration.
   `-hls_time 2` in copy mode is limited by the **camera GOP**; with GOP=4s you can never
   cut a 2-second segment.

### How the HLS latency bill adds up

`latency ≈ segment duration × segments the player is behind + current partial segment`
- Default `hls_time=2 / list=6`, player starts at 3 segments → **6–8 seconds** (exactly the
  reported number);
- Change to `hls_time=1 / list=3` + `independent_segments` → player starts at 1–2 segments
  → **1–3 seconds**;
- The player must cooperate: hls.js `liveSyncDurationCount=1`, `maxBufferLength=2`; VLC and
  friends are likewise 3 segments behind by default — if the player cannot be changed,
  switch to FLV.

### To get under 1 second

HLS is a "download the segment then play" protocol; the physical floor is what it is.
To get <1s you must use **HTTP-FLV** (`-f flv` + flv.js/ffplay); measured FLV matches a
direct camera connection. The prerequisite is that the FLV relay forwards each chunk
immediately, with no packet-accumulation queue in between.

### Connected constraints when lowering latency

- In transcode mode align GOP to the segment duration (`-g <fps>` +
  `-force_key_frames expr:gte(t,n_forced*1)`), or segments cannot be cut finer and changing
  `hls_time` is pointless;
- In copy mode you follow the camera GOP — unchangeable → first check keyframe spacing with
  `ffmpeg -vf select=eq(pict_type\,I),showinfo`;
- Pushing `hls_list_size` down to 3 weakens jitter resistance on poor networks — do not
  squeeze too hard on public / lossy links.

---

## 11. Hardening checklist (apply it once)

- [ ] RTSP input: `-rtsp_transport tcp -timeout <us>` (older versions `-stimeout`), **never `-rw_timeout`**
- [ ] RTSP handshake-level preflight before start (OPTIONS); allow on timeout, block only on refusal
- [ ] Stall detector: alive but no frames for N seconds → forced reconnect (increasing backoff, do not hammer the device)
- [ ] Encoder capability **benchmarked** + cached + auto-degradation chain + degradation reason visible to the user
- [ ] One process, one input, multiple outputs (`-map 0:a:0?`)
- [ ] Prefer `-c:v copy` stream-copy in auto mode; fall back to re-encode only on container incompatibility
- [ ] Split stderr on `[\r\n]` and read to EOF
- [ ] Four task states: starting / running / error / stopped, with raw errors returned
- [ ] `start()` return value checked; no false success reports
- [ ] Stop kills the process tree; shutdown calls `stop_all()`; startup cleans orphans (verify process name + kind whitelist)
- [ ] Finalization paths unconditional (do not return just because "not running yet"); catch `CancelledError` explicitly
- [ ] GUI shows available encoders on this machine + offers a manual "clean up leftovers" entry
- [ ] Packaging: backend runs in-process (no self-spawn); port precheck + attach + disconnect self-healing + "Restart service"
- [ ] Every failure message includes the log path; no raw requests exceptions on the UI
- [ ] Self-check script covers A–F + startup chain (double-launch / no leftovers after force-kill / correct process count), green without a device
- [ ] Latency: measure the three baselines first (direct / FLV / HLS), do not blame encoding; HLS with 1s segments + list 3 + independent_segments
- [ ] Live transcode aligns GOP to 1s and forces keyframes; in copy mode confirm camera GOP spacing first
