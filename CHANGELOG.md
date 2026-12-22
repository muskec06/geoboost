# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.2.1] - 2026-12-22

### Security
- The 1-RTT gate now refuses requests from web pages. It only accepts a `Host` of `127.0.0.1`, `localhost` or `[::1]` on the gate port, and rejects requests that carry `Origin` or `Sec-Fetch-*` headers. Before, a malicious page could use DNS rebinding to make your ground server fetch addresses on its own network and read the response.
- Ground server (`server/satmux.py`): connects only to public addresses by default, also after redirects, so a client cannot reach the server's localhost, private network or cloud metadata service. Use `--allow-private` or `SATMUX_ALLOW_PRIVATE=1` to allow them. Decompressed frames are capped at 4 MB.
- The control panel and the local HTTP proxy cap the size of a request head (16 KB and 64 KB) and refuse a head that is cut off.

### Fixed
- One app that stops reading a connection no longer freezes every other connection on the same carrier. Unread data is buffered per connection, up to 8 MB; past that, only that connection is reset.
- A failed gate request no longer leaves its stream registered.
- The keystream compatibility test now checks a fixed vector from `satmux.py` instead of passing when no vector was given.
- README download links now point to `muskec06/geoboost` instead of the `OWNER` placeholder.

## [0.2.0] - 2026-11-12

First public release under the name **GeoBoost**.

### Added
- English user interface: panel, tray menu, log and error messages.
- Automatic port fallback: if a local port is busy, the next free port is used and saved.
- Restores leftover system settings from pre-rename builds (`%APPDATA%\satmux`) on start.
- Satellite-link emulator and reproducible latency benchmark (`tools/`).
- GitHub Actions workflow that builds and tests every push and publishes `v*` tags as releases.

### Changed
- Renamed from "satmux for Windows" to GeoBoost (`geoboost.exe`, `%APPDATA%\GeoBoost`).
- Default local ports moved away from common dev-server ports: SOCKS5 `11080`, HTTP `18080`, gate `18081`, panel `18090`.
- Server installer installs a `geoboost` systemd service (`/etc/geoboost.env`, `/opt/geoboost`).

## [0.1.1] - 2026-11-12 (pre-release)

### Fixed
- The panel failed to open when port 8090 was taken by another application.

## [0.1.0] - 2026-11-12 (pre-release)

### Added
- Initial Windows client: satmux v3 protocol (12 warm carriers, SOCKS5, HTTP/CONNECT, 1-RTT gate).
- Tray icon, local control panel, built-in speed test.
- Windows integration (system proxy, git, env vars) with snapshot/restore, fallback and crash recovery.
- DPAPI-protected PSK and a hardened server installer.
