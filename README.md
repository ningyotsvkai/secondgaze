<div align="center">

<img src="https://secondgaze.app/favicon.svg" width="84" height="84" alt="DOT — SecondGaze Mascot" />

# SecondGaze

**A second gaze on live.**  
Local-first desktop app for livestreams, synced chat, full-text search, analytics, and clips.

[![Release](https://img.shields.io/badge/pre--release-v0.2.0--beta.35-4f6bff?style=flat-square)](https://github.com/ningyotsvkai/secondgaze/releases)
[![Roadmap](https://img.shields.io/badge/v0.3-January%202027-2ad4b8?style=flat-square)](https://secondgaze.app)
[![License](https://img.shields.io/badge/license-MIT-e14b7b?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-1e293b?style=flat-square)](#install-portable-no-installer)
[![Local-First](https://img.shields.io/badge/architecture-local--first%20%7C%20zero%20telemetry-0e9f88?style=flat-square)](#architecture--open-source)

[Website](https://secondgaze.app) · [Releases](https://github.com/ningyotsvkai/secondgaze/releases) · [Security](SECURITY.md) · [License](LICENSE)

</div>

---

## What is SecondGaze?

**SecondGaze** sits quietly alongside your livestreams: it records broadcasts locally, captures chat in exact sync, makes speech and chat searchable, and turns live moments into clips.

Everything essential runs directly on your own computer — **no account, no installer, no telemetry**.  
Its mascot **DOT** shows what the app is doing (live, recording, transcribing, idle, offline-local) without clutter.

> **Independent tool:** SecondGaze is not affiliated with, sponsored by, or endorsed by Twitch, Kick, YouTube, TikTok, or Instagram.

---

## Features

| Area | What it does (100% local) |
| :--- | :--- |
| **Live & Archive** | Automatic live detection, seekable local MP4 recording, local archive management |
| **Synced Timeline** | Video, chat, audio waveform, and transcripts aligned to the millisecond |
| **Search & Transcript** | Instant FTS5 full-text search across chat and speech (local Whisper or your own API key) |
| **Clips & Studio** | Guided 3-step clip editor, 9:16 safe zones, captions, loudness leveling, multi-cut studio |
| **Cross-Platform** | Unified creator view across **Twitch, Kick, YouTube, TikTok, and Instagram** |
| **Analytics & Network** | Audience trends, schedules, raids, overlaps, moderation insights, and exportable reports |
| **Themes & Appearance** | Base design structures with light/dark modes, 5-color palettes, and contrast controls |

---

## Who is it for?

- **Streamers** — Back up broadcasts, spot highlights, and review schedules over time.
- **Editors** — Jump straight to exact quotes, trim cleanly, and export clips quickly.
- **Communities** — Rediscover moments, chat reactions, and recurring topics across streams.
- **Marketing & Agents** — Keep air times, growth, campaign phases, and reports organized.
- **Researchers** — Analyze timelines, audience overlaps, and chat dynamics in open local formats.

---

## Install (Portable, No Installer)

1. Download the signed OSS ZIP from **[GitHub Releases](https://github.com/ningyotsvkai/secondgaze/releases)** (or through [secondgaze.app](https://secondgaze.app)).
2. Verify **SHA-256** and **Minisign signature** (public key ID: `E2CE0B489104E9FF`):
   ```powershell
   Get-FileHash .\TwitchScope-0.2.0-beta.35-win64.zip -Algorithm SHA256
   ```
3. Check the **VirusTotal** scan report linked on the release page.
4. Extract to any writable folder and launch `SecondGaze.exe` (or `TwitchScope.exe` on `0.2.x` builds).

> **Windows SmartScreen note:** Because SecondGaze ships as a free open-source project without a commercial EV code-signing certificate, Windows may show a SmartScreen warning on first launch (*More info → Run anyway*). In-app updates are cryptographically verified via Minisign + SHA-256 before applying and include automatic backup & rollback.

---

## Architecture & Open Source

SecondGaze is built as a modular **local-first** desktop application with **zero operator/admin code** included in this repository or in any public release build:

| Path | Responsibility |
| :--- | :--- |
| `apps/desktop` | Tauri v2 desktop shell (React + TypeScript frontend, Rust backend bridge) |
| `crates/scope-domain` | Pure data types and domain models (no I/O) |
| `crates/scope-core` | Streaming capture, local SQLite/FTS5 storage, chat sync, analytics, reports |
| `crates/scope-ai` | Local Whisper / BYOK transcription, summaries, and FFmpeg clip export |

- **Open local storage:** Recordings, chat shards, and indexes live in standard formats (`MP4`, `SQLite/FTS5`, `JSON`) inside your own data folder.
- **Zero telemetry:** No tracking cookies, no ads, and no background uploads of your local archives.
- **Optional cloud sync:** The desktop client stays fully usable standalone without any account or server. Optional cloud services are strictly separate and are not part of this repository.

---

## Build from Source

Requirements:
- **Rust** (stable MSVC, ≥ 1.90) + Visual Studio Build Tools (C++ workload)
- **Node.js** ≥ 24
- **FFmpeg** (`ffmpeg.exe` & `ffprobe.exe` on `PATH` or inside `apps/desktop/src-tauri/resources/bin/`)

```powershell
cd apps/desktop
npm ci
npm run build
cd ../..
cargo build --release -p scope-desktop --features custom-protocol --bin SecondGaze
```

> `custom-protocol` embeds the built frontend into the executable. Without it the window stays empty.

Checks before opening a pull request:

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cd apps/desktop
npm run build
npm test
```

> This repository reflects the public open-source tree exported from the maintainers' workspace. Issues and pull requests are welcome.

---

## Security & Responsible Use

- Please report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).
- Users are solely responsible for the content they record, store, clip, or publish and for complying with applicable laws and third-party platform terms of service.
- Provided **"as is"**, without warranty of any kind, under the [MIT License](LICENSE). Bundled third-party components (such as FFmpeg) remain subject to their respective licenses.
