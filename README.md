# BodyCam

**Automatic session recording for gamers — powered by OBS.**

BodyCam sits in your system tray and watches for your game to launch. When it detects it, it tells OBS to start recording. When you exit, it stops and saves the session. You review footage, mark moments during gameplay, and extract clips — without ever touching OBS manually.

---

## What it does

- **Auto-records** — detects your game launching and starts OBS recording automatically
- **Hotkey markers** — press a key mid-game to drop a checkpoint or flag an incident without alt-tabbing
- **Multi-track audio** — records each audio source (game, mic, Discord, Spotify, etc.) on separate tracks so you can mute individual sources when clipping
- **Clip extraction** — lossless instant cuts with no re-encoding; choose which audio tracks to keep
- **Discord export** — re-encodes to a file sized for Discord's upload limits
- **Live dashboard** — shows recording status, a live timer, and your marker/incident buttons while in-session
- **Session browser** — review all past sessions with thumbnails, markers, and storage info
- **ShadowPlay integration** — detects NVIDIA Instant Replay state via NVML and can auto-toggle it at session start
- **Auto-updates** — checks for new releases on startup and shows a banner if one is available

---

## Requirements

BodyCam itself is a single `.exe` — no Python needed. But three things must be installed on the machine:

| Dependency | Purpose | Link |
|---|---|---|
| **OBS Studio** | Does the actual recording | https://obsproject.com |
| **VLC media player** | In-app video playback | https://www.videolan.org/vlc/ |
| **ffmpeg** (in PATH) | Clip cutting and export | https://ffmpeg.org |

---

## Setup

See [docs/SETUP.md](docs/SETUP.md) for the full step-by-step setup guide covering OBS configuration, ffmpeg PATH setup, audio track routing, and first-run configuration.

---

## Building from source

Requires Python 3.11+, Windows 10/11.

```
pip install -r requirements.txt
python main.py          # run from source
build.bat               # build dist/BodyCam.exe
```

See [README_BUILD.txt](README_BUILD.txt) for full build instructions.

---

## Default hotkeys

| Key | Action |
|---|---|
| **F9** | Checkpoint — marks the current moment |
| **F10** | Incident — flags the moment and tags the session |

Hotkeys are fully configurable in Settings and update everywhere in the UI automatically.
