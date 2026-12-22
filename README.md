# second.gaze (Open-Source Desktop Client)

**second.gaze** is a local-first desktop application (Rust + Tauri v2 + React) for livestream archiving, chat & stream analytics, multi-platform creator tracking, and multi-cut Clip Studio editing.

## Architecture

- **100% Local-First & Open Source:** Works standalone without any backend, account, or cloud subscription. Local SQLite storage, local FFmpeg recording/clipping, and local analytics run entirely on your machine.
- **Optional Licensed Cloud Sync (.tsaccess):** Users with a signed .tsaccess cloud license container can optionally connect to the SecondGaze Cloud Backend for 24/7 cloud recording, cross-device sync, cloud AI transcription/summaries, and curated cloud themes.
- **No Operator Admin Code:** Operator backend administration (Admin Cockpit) is strictly excluded from this open-source repository and all public builds.

## Official Signed Downloads

- Download Portal: https://secondgaze.app/download
- Stable Update Manifest: https://secondgaze.app/updates/latest.json
- Public Beta Update Manifest: https://secondgaze.app/updates/beta.json

All official portable ZIP releases are cryptographically signed with Minisign and verified via SHA-256 + VirusTotal.

## License

Released under the [MIT License](LICENSE).