# Changelog

All notable changes to LARP are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-20

Initial public release of **LARP** (*Lightweight Adaptive Routing Panel*) for Windows 10/11 x64.

### Added
- **Four-Mode Network Switcher:** Native Rust/Win32 system tray app (**~4–5 MB** idle Private RAM, `0.00 s` idle CPU, **0 daily UAC prompts**) switching cleanly between **Normal Internet**, **Cloudflare WARP**, **VPN Server Pool**, and **Smart Routing**.
- **Built-in WireGuardNT & Cloudflare WARP / MASQUE (`:443`):**
  - Embedded signed `wireguard.dll` and `wintun.dll` tunnel host with zero external WireGuard GUI required.
  - Self-enrolling Cloudflare WARP WireGuardNT client with automatic lowest-latency edge selection and native Rust TLS/HTTP2 MASQUE (`:443`) fallback for UDP-restricted networks.
- **Multi-Server VPN Pool & Smart Failover:**
  - Single-UAC drag-and-drop or Explorer double-click import for WireGuard (`.conf`, `.wg`), OpenVPN (`.ovpn`), AmneziaWG, and `.zip` bundles.
  - Parallel ICMP/TCP RTT probing, jitter-aware scoring, pinned server selection, stall detection, and automatic failover.
- **Smart Routing (`Websites` · `Apps` · `Advanced`):**
  - Local HTTP/SOCKS5 proxy + Windows PAC routing with presets (*Balanced Privacy*, *Speed First*, *Custom*), curated category packs, custom domain/CIDR overrides, region pinning, live rule tester, `.txt` rulelist import/export, and optional TLS ClientHello split (ISP Bypass).
  - First-class installed desktop app discovery (Registry + App Paths + `.lnk` parser) with native `.exe` icons, per-app `Route (TUN)` lanes (`Auto`, `Direct`, `WARP`, `VPN`), and strict **Leak Lock** firewall enforcement (with `Direct` ↔ `Leak Lock` mutual exclusion).
  - Optional headless **`sing-box` 1.14+ TUN** plugin (`LarpSingBox`) for full-device per-app TCP/UDP routing (`0 MB` when off, `~30 MB` while active) — supporting simultaneous multi-lane egress across Direct, WARP, and multiple same-provider VPN regions.
  - Duplicate-IP (`5010`) conflict detection in PAC mode with clear TUN guidance and coalesced `WM_NET_CHANGED` / `UpdateAdaptive` handling to eliminate retry storms.
- **Verified Optional Headless Engines:** On-demand WinHTTP downloads with HTTPS host allowlists, SHA-256 checksums, and Windows Authenticode (`WinVerifyTrust`) checks for OpenVPN 2.7 DCO, AmneziaWG, `sing-box`, and Wintun.
- **Protection & Daily Comfort:** Crash-safe Dynamic WFP Kill Switch (`LarpKillSwitch`), **Quick Pause** (5/15/30 min), event-driven **Wi-Fi Auto-Protect** with captive-portal awareness, adaptive dark/light Fluent 2 UI matching Windows 11 system accent color, resizable & maximizable **LARP Manager** with DPI-verified layouts and **`ⓘ` info popovers**, optional hotkey (`Ctrl+Alt+Shift+V`), and privacy-sanitized **Copy Diagnostics**.
- **Packaging & Release Hygiene:**
  - In-place upgrade friendly Inno Setup 6 installer (`LARP-Setup-x64.exe`) with `AppMutex` detection.
  - Ready-to-run **`LARP-Portable-x64.zip`** bundle with signed drivers and licenses.
  - Automated GitHub Actions CI & Release workflows (`clippy --all-targets --locked -- -D warnings`, **115 passing unit tests**, `cargo build --release --locked`).
