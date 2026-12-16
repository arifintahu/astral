# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org).

## [Unreleased]

## [1.3.0] - 2026-12-16

### Highlights

- **Install with Docker:** every release is now published to `ghcr.io/arifintahu/astral` (linux/amd64), so Astral runs with one `docker run` or `docker compose pull`, no build needed. (#45)
- **Docker keeps your history:** the database now lives on the volume, so historical metrics survive a container being recreated or upgraded. (#45)

### Added

- **Docker image:** every release is published to `ghcr.io/arifintahu/astral` (linux/amd64), tagged with its version and `latest`, so Astral installs with `docker run` or `docker compose pull`. (#45)

### Changed

- **Dependencies:** Rust minor and patch updates (clap, serde, serde_json, rust-embed, sha2, uuid and others); the web toolchain moves to Svelte 5.59 and Vite 8.4; the Docker build uses Rust 1.100 and Node 26; CI uses `actions/setup-node` 7.2.0 and `action-gh-release` 3.0.5. (#34, #37, #40, #42, #43, #44)

### Fixed

- **Docker keeps history across containers:** the image now runs from `/app/data`, so `astral.db` is written to the volume instead of the container's own filesystem. (#45)

## [1.2.0] - 2026-11-08

### Highlights

- **Close to zero when idle:** on a 4-vCPU VPS, Astral now uses 0.03% of one core with nobody connected (5.88% in 1.1.1) and 7.2 MB of memory (8.5 MB). It samples every 10 seconds while no dashboard is open and every second while one is. (#25)
- **Less than half the memory once someone signs in:** 7.7 MB with a signed-in dashboard open, down from 18.1 MB, because a login no longer leaves the 9 MiB password-hash buffer behind. (#25)
- **A new look:** a status headline ("All systems nominal." or "CPU is running hot.") above four metric tiles that are also the tabs of one hero chart, with a live 60-second view and 6H / 24H / 7D / All history. (#13)
- **Tidier database:** the SQLite log file stays under 1 MB instead of resting at about 4 MB, and a failed retention cleanup is now logged. (#30)

### Added

- **`./benchmark.sh` reports idle CPU, current memory and thread count,** so the README numbers can be reproduced. (#25)

### Changed

- **Far lower CPU use:** the collector no longer rescans every process every second. Measured on the VPS against 1.1.1: idle 5.88% to 0.03% of one core, idle with the process list on 10.87% to 0.27%, one dashboard open with the process list on 12.80% to 2.27%. A dashboard that connects still gets its first update within about a second. (#25)
- **The process list is rescanned every 3 seconds** instead of every second; the last list is resent in between, so the stream is unchanged. (#25)
- **Fewer threads and connections:** two async workers and at most two SQLite connections, so 5 threads instead of 7 to 9. (#25)
- **Network and disk rates are per second:** they are computed from the time since the previous sample, so the sample interval no longer changes what the dashboard shows. History averages are weighted by the time each sample covers. (#25)
- **Keep-alive comments** on the live stream are sent every 15 seconds instead of every second. (#25)
- **New "volt" design:** a lime accent on near-black. Below the hero chart are the top processes and a details panel with load average, swap and mounts. Login, Settings, alert history, alert toasts and a sign-out confirmation are restyled. (#13)
- **The headline follows your alert thresholds:** "running warm" and "running hot" use the CPU and memory limits from Settings instead of a fixed 70% / 90%. (#13)
- **Tab icon and install icon** match the new logo. (#13)
- **Dependencies:** `hmac` 0.13 and `sha2` 0.11 (moved together), `tower-http` 0.7 and the Rust minor and patch updates (tokio, axum, reqwest, clap, serde and others); the web toolchain moves to Vite 8, plugin-svelte 7, Tailwind 4.3 and Svelte 5.57 (the production script is about 6 KB larger); the Docker build uses Rust 1.98 and Node 25. `sysinfo` stays on 0.36 on purpose: 0.40 measured slower with the process list on. (#15, #16, #17, #22, #26, #27, #28)

### Fixed

- **The database log no longer sits at 4 MB:** the SQLite write-ahead log was left at about 4 MB (2.9 MB on a real server whose database was 90 KB). It now checkpoints sooner and is truncated to at most 1 MB; in a test of 3,000 writes it ended at 0.8 MB instead of 4.1 MB. (#30)
- **Failed retention cleanups are logged:** a locked or full database used to fail the cleanup silently, so a table could keep growing unnoticed. The failure now shows up as a warning. (#30)
- **One login held about 9 MB for good:** on Linux, glibc kept the 9 MiB password-hash buffer in memory after the first login. A signed-in dashboard now uses 7.7 MB instead of 18.1 MB. (#25)
- **A spare receiver pinned old samples:** the live metrics channel kept an unused receiver that held 100 samples in memory and made the collector think someone was always watching. It is gone and the buffer is 16 slots. (#25)
- **Login animation loop:** the signal trace no longer snaps back at the end of each loop. (#13)
- **Windows load average:** it is hidden on Windows, where the system reports no load average and the dashboard used to show 0.00. (#13)
- **Disk tile and mounts agree:** the tile and headline use the root (or system) mount, and the mounts panel lists it first. The disk headline no longer mentions an alert threshold, because there is no disk alert. (#13)
- **Login page over HTTP:** it says "Unencrypted connection (HTTP)" instead of always claiming the connection is encrypted. (#13)

## [1.1.1] - 2026-10-27

### Highlights

- **Lower memory use:** idle peak memory dropped from 23.5 MB to 13.5 MB (measured on WSL) by moving the startup password hash to the OWASP 9 MiB Argon2 profile. (#11)
- **A redesigned interface:** a new token-based design system with Geist fonts, a custom SVG history chart, and a settings drawer. (#9)

### Changed

- **Argon2 profile:** the startup hash uses 9 MiB (t=4) instead of the crate default of 19 MiB. (#11)
- **UI redesign:** new cards, sparklines, a custom SVG chart in place of uPlot, and a split-layout login page. (#9)

### Added

- **Revoke all sessions:** `POST /api/sessions/revoke` signs out every device. (#9)
- **Load average:** the live stream carries `cpu_load` (1, 5 and 15 minute averages). (#9)

### Fixed

- **Benchmark:** `benchmark.sh` reported current memory about 1 ms after start and called it the peak. It now warms up and reads `VmHWM`. (#11)

## [1.1.0] - 2026-04-25

### Highlights

- **Settings without a restart:** change the CPU and memory alert thresholds, process monitoring, retention and the Slack webhook from the dashboard.
- **Alert history:** past alerts are kept on the server and shown in a drawer.
- **Safer sign-in:** sessions use `HttpOnly` cookies instead of browser storage, and sign-in tokens can be revoked. (#7, #8)

### Added

- **Dynamic configuration:** `GET` and `POST /api/settings` for process monitoring, alert thresholds, retention days and a Slack webhook. (#8)
- **Alert history:** `GET /api/alerts/history`. (#8)
- **CSV export** of historical metrics at `/api/history/export`. (#8)
- **Disk I/O rates** are stored with each history point. (#8)

### Changed

- **Session auth:** `HttpOnly; SameSite=Strict` cookies replace `sessionStorage` tokens. (#8)
- **Docker Compose** binds the web UI to `127.0.0.1` by default. (#7)
- **Process list** is off unless you pass `--enable-process-list` or turn it on in Settings. (#7)

### Security

- Session revocation by token signature, with a per-login nonce so tokens are unique. (#7)
- Webhooks must be HTTPS and have a timeout. (#7)
- A Content Security Policy and HSTS are sent on every response. (#7)
- SQLite runs in WAL mode, and the login rate limiter no longer leaks memory. (#7)
- Credentials can come from `ASTRAL_AUTH`, and passwords containing `:` parse correctly. (#7)
- Alerts have a 15-minute cooldown per kind so a sustained problem does not flood a webhook. (#7)

## [1.0.0] - 2026-03-07

First stable release.

### Highlights

- **One small binary:** the Svelte frontend is embedded in the Rust binary, with no runtime dependencies on the host.
- **Live and historical metrics:** CPU, memory, network and disk over Server-Sent Events, with 6 hours, 24 hours and 7 days of history in an embedded SQLite database.
- **Alerts:** sustained high CPU or memory (5 minutes) sends a webhook and shows a toast in the dashboard.
- **Ready to deploy:** a Docker setup that monitors the host, and release binaries for Linux, Windows and macOS. (#2, #3)

### Added

- A top-processes list, per-disk I/O, network sparklines and a web app manifest with a service worker. (#1)
- Session-token sign-in with Argon2 password hashing and login rate limiting. (#1, #5)
- A benchmark script and a size-optimised release build: about 7 MB, ready in about 1.5 ms. (#4)
- The MIT license.

[Unreleased]: https://github.com/arifintahu/astral/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/arifintahu/astral/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/arifintahu/astral/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/arifintahu/astral/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/arifintahu/astral/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/arifintahu/astral/releases/tag/v1.0.0
