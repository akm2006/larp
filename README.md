# LARP — Lightweight Adaptive Routing Panel

> **Pretend to be anywhere — without giving up 500 MB of RAM or toggling VPNs for every banking site.**

<p align="center">
  <img src="assets/larp-logo.svg" width="152" alt="LARP Logo" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=flat-square&logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Rust-Win32%20Native-DEA584?style=flat-square&logo=rust" alt="Rust Win32" />
  <a href="#quick-start"><img src="https://img.shields.io/badge/WinGet-akm2006.LARP-0078D4?style=flat-square" alt="WinGet" /></a>
  <img src="https://img.shields.io/badge/Version-v1.0.0-blue?style=flat-square" alt="v1.0.0" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License" />
  <a href="https://github.com/akm2006/larp/actions/workflows/ci.yml"><img src="https://github.com/akm2006/larp/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
</p>

## Why LARP Exists

Modern VPN and Cloudflare WARP desktop clients bundle heavy Flutter/Electron UIs that consume **150–500 MB of RAM** even when idle — and force you into an all-or-nothing toggle every time a banking site, UPI app, streaming service, or game rejects a VPN exit IP.

**LARP** replaces that clutter with one native Windows 10/11 system tray app written in Rust that embeds its own tunnel hosts and lets you switch cleanly between **four modes** with **0 daily UAC prompts**:

- **Normal Internet** — Direct ISP connection with zero background tunnels running (**~4–5 MB private RAM**, `0.00 s` idle CPU).
- **Cloudflare WARP** — Built-in WireGuardNT enrollment and native Rust TLS/HTTP2 MASQUE (`:443`) fallback — no 120 MB MSI or 500 MB Flutter GUI required.
- **VPN Server Pool** — Multi-server WireGuard (`.conf`, `.wg`, `.zip`), OpenVPN (`.ovpn`), and AmneziaWG pool with parallel RTT pre-flight probes, jitter-aware scoring, and automatic failover across Proton, Mullvad, IVPN, or self-hosted servers.
- **Smart Routing** — Automatic per-website and per-app routing across **Direct**, **WARP**, and **VPN** lanes, with curated category packs, optional DPI SNI splitting on Direct sites, and optional full-device per-app TUN routing via `sing-box`.

---

## Screenshots

<table>
  <tr>
    <td align="center" width="32%">
      <img src="assets/screenshots/tray-flyout.png" alt="LARP Tray Flyout" /><br />
      <sub><b>Tray Flyout</b> — 1-click mode switching</sub>
    </td>
    <td align="center" width="68%">
      <img src="assets/screenshots/smart-routing-websites.png" alt="Smart Routing Websites" /><br />
      <sub><b>Smart Routing · Websites</b> — presets, categories &amp; custom rules</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="assets/screenshots/smart-routing-apps.png" width="49%" alt="Smart Routing Apps" />
      <img src="assets/screenshots/manager-advanced.png" width="49%" alt="LARP Manager Advanced" /><br />
      <sub><b>Smart Routing · Apps</b> (per-app TUN &amp; Leak Lock) &nbsp;·&nbsp; <b>Manager · Advanced</b> (built-in &amp; optional headless engines)</sub>
    </td>
  </tr>
</table>

---

## Measured Footprint (Windows 11 x64)

| Metric | Official WARP / VPN GUI | LARP v1.0.0 |
|---|---:|---:|
| Idle Private RAM (Direct) | ~150–510 MB | **~4–5 MB** |
| Idle CPU (10 s delta) | background chatter | **0.00 s** |
| Installer (`LARP-Setup-x64.exe`) | ~120+ MB MSI | **~3.15 MiB** (includes signed `wireguard.dll` &amp; `wintun.dll`) |
| Portable Bundle (`LARP-Portable-x64.zip`) | — | Ready-to-run `larp.exe` + `drivers/amd64/` + licenses |
| Optional `sing-box` TUN Plugin | always-on service | **0 MB off / ~30 MB active** |
| Daily UAC Prompts | — | **0** (least-privilege service DACLs) |

---

## Built-In vs. Optional Engines

LARP keeps the default install lean and is transparent about what runs built-in versus what is downloaded on demand:

| Engine / Feature | Status | Notes |
|---|---|---|
| **WireGuardNT** (`.conf`, `.wg`, `.zip`) | **Built-in** | Uses signed `wireguard.dll` bundled with LARP; zero external WireGuard GUI needed. |
| **Cloudflare WARP** (WGNT + MASQUE `:443`) | **Built-in** | Self-enrolls directly with Cloudflare API; auto-selects lowest-latency edges with HTTPS `:443` fallback. |
| **Browser Smart Routing** (PAC + HTTP/SOCKS5) | **Built-in** | Local loopback proxy (`127.0.0.1`) + optional TLS ClientHello split for ISP throttling bypass. |
| **Dynamic WFP Kill Switch & App Leak Lock** | **Built-in** | Crash-safe `FWPM_SESSION_FLAG_DYNAMIC` Windows Filtering Platform guard. |
| **OpenVPN 2.7 DCO** (`.ovpn`) | **Optional headless** | Downloaded & Authenticode-verified on demand; zero GUI or idle services. |
| **AmneziaWG** (DPI obfuscation) | **Optional headless** | Downloaded & verified on demand only when importing obfuscated profiles. |
| **`sing-box` TUN** (per-app TCP/UDP) | **Optional plugin** | Enables full-device routing for games, Discord, torrents, and non-proxy CLI tools (`0 MB` when off). |

---

## Core Features

- **Tray Flyout & Full Manager Window:** Left-click the taskbar Chameleon icon for instant mode switching, live connection state, 1-click public IP copy, Quick Pause, and server rotation. Right-click for the classic Win32 context menu. Open **LARP Manager** for 5 focused tabs: *Overview*, *Smart Routing*, *VPN Servers*, *Protection*, and *Advanced*.
- **Smart Routing (`Websites` · `Apps` · `Advanced`):**
  - *Websites:* Pick a preset (*Balanced Privacy*, *Speed First*, *Custom*), toggle curated category packs, or add custom domain/CIDR overrides (with longest-suffix precedence and a live rule tester).
  - *Apps:* Browse installed desktop apps with real `.exe` icons, assign per-app `Route (TUN)` lanes (`Auto`, `Direct`, `WARP`, `VPN`), or toggle strict **Leak Lock** firewall protection (with Direct ↔ Leak Lock mutual exclusion enforced automatically).
  - *Advanced:* Unmatched-site default lane, ISP Bypass (DPI SNI split), in-RAM recent site viewer, local HTTP/SOCKS5 proxy URL copy, fixed-port option, and `.txt` rulelist import/export.
  - Built-in click-to-open **`ⓘ` info popovers** explain every technical concept without cluttering daily screens.
- **Smart VPN Pool & Failover:** Imports `.conf`, `.wg`, `.ovpn`, and `.zip` profiles in one UAC prompt via drag-and-drop or Explorer double-click association. Probes servers concurrently with ICMP/TCP RTT scoring, detects stalls after sleep, and fails over automatically.
- **Protection & Daily Comfort:** One-click **Quick Pause** (5/15/30 min), **Trusted Wi-Fi Auto-Protect** with event-driven `wlanapi.dll` notifications and captive-portal awareness, adaptive dark/light theme matching Windows 11 system accent color, optional global hotkey (`Ctrl+Alt+Shift+V`), and privacy-sanitized **Copy Diagnostics**.

---

## Quick Start

Install via **WinGet** (recommended):

```powershell
winget install akm2006.LARP
```

Or download **`LARP-Setup-x64.exe`** (or extract **`LARP-Portable-x64.zip`**) directly from [Releases](https://github.com/akm2006/larp/releases/latest).

1. Launch `larp.exe` (first run opens the setup wizard automatically).
2. In **LARP Manager**:
   - Click **Setup Native (1 UAC)** on *Cloudflare WARP* if you want zero-MSI WARP.
   - Drag and drop your `.conf` / `.wg` / `.ovpn` / `.zip` VPN configs into **VPN Servers** and click **Import (1 UAC)**.
   - Optionally configure **Smart Routing** (and install `sing-box` TUN only if you want per-app routing for non-browser apps).
3. Use the taskbar **Chameleon** icon daily with **0 UAC prompts**.

---

## Windows SmartScreen & Verification

Because `v1.0.0` is not yet Authenticode-signed, Windows Defender SmartScreen may display *"Windows protected your PC"* on first launch (click **More info → Run anyway** only after verifying the download). We plan to enroll in [SignPath Foundation](https://signpath.org/) free OSS code signing after launch.

Verify any downloaded release file against **`SHA256SUMS.txt`** from the same GitHub Release:

```powershell
Get-FileHash .\LARP-Setup-x64.exe -Algorithm SHA256
Get-FileHash .\LARP-Portable-x64.zip -Algorithm SHA256
```

---

## Updating LARP

- **WinGet:** Update anytime with `winget upgrade akm2006.LARP`.
- **In-place installer upgrade:** Or download the latest `LARP-Setup-x64.exe` from [Releases](https://github.com/akm2006/larp/releases/latest) and run it over your existing install. It closes a running tray instance cleanly and preserves all settings, VPN servers, and Smart Routing rules.
- **Background service host:** If a release updates the privileged service host, **LARP Manager → Advanced** displays a one-click **Update Service** prompt (`1 UAC`).

---

## CLI Reference

```powershell
# Launch the tray app
larp.exe

# Open the Tray Flyout or Setup Wizard / Manager (focuses existing instance)
larp.exe --flyout
larp.exe --wizard

# Import WireGuard / AmneziaWG / OpenVPN / ZIP profiles (Admin / self-elevates)
larp.exe --import C:\path\to\configs\ --user-sid <SID> [--mtu-1280]

# Remove an imported tunnel
larp.exe --remove <id> --pool-path <path>

# Grant or revoke non-admin start/stop rights on official CloudflareWARP
larp.exe --enable-warp --user-sid <SID>
larp.exe --disable-warp

# Enable or disable Dynamic WFP Kill Switch service
larp.exe --enable-killswitch --pool-path <path> --user-sid <SID>
larp.exe --disable-killswitch

# Update privileged service host binary in C:\ProgramData\LARP
larp.exe --sync-service-host --pool-path <path>

# Remove all LARP-managed services, restore proxy & WARP DACL backup
larp.exe --uninstall --pool-path <path>
```

---

## Build From Source

Prerequisites: Windows 10/11 x64, Rust stable (`x86_64-pc-windows-msvc`), Windows SDK (`rc.exe`), and optionally [Inno Setup 6](https://jrsoftware.org/isinfo.php) to build the installer.

```powershell
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo build --release --locked

# Optional: compile installer into dist\LARP-Setup-x64.exe
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" installer\larp.iss
```

---

## Repository Layout

```text
src/
  main.rs          Tray app entry, theme/DPI, WndProc, message loop
  orchestrator.rs  Tunnel lifecycle, switching, verification, SCM watchers
  tray_menu.rs     Native context menus & flyout snapshot builder
  flyout.rs        Left-click Fluent 2 tray flyout
  fluent.rs        32-bit DIB canvas, SDF glyphs, Fluent 2 controls
  wizard/          LARP Manager & Setup Wizard (mod, paint, actions, dialogs, info)
  setup/           CLI, sanitizers, WinHTTP downloader, engines, registry
  adaptive.rs      Local HTTP/SOCKS5 Smart Router, PAC server, DPI split
  rules.rs         Adaptive presets, packs, domain/CIDR/app rule engine
  singbox.rs       Optional headless sing-box v1.12–v1.14 TUN host
  wgnt.rs          Embedded WireGuardNT host & config parser
  masque.rs        Native Rust TLS/HTTP2 MASQUE :443 client over Wintun
  ovpn_svc.rs      Headless OpenVPN SCM service wrapper
  killswitch.rs    Crash-safe Dynamic WFP Kill Switch & App Leak Lock
  apps.rs          Installed desktop app discovery, .lnk parser, icon extraction
  pool.rs          Multi-server pool storage & parallel RTT probing
  probe.rs         Cloudflare trace, ipify IPv4/IPv6 & captive portal probes
  scm.rs           Event-driven Windows SCM & IP change watchers
  wifi.rs          Event-driven wlanapi.dll auto-protect engine
  warp_native.rs   Cloudflare WARP API registration & edge scanning
  warp_cli.rs      Optional official warp-cli integration
  config.rs        AppConfig, paths, logging, engine state classification
  diag.rs          Privacy-sanitized diagnostics report builder
  netutil.rs       Shared lock recovery, Win32 address, JSON & endpoint helpers
  icons.rs         Procedural Chameleon tray icon rasterizer
drivers/           Signed wireguard.dll / wintun.dll & upstream licenses
installer/         Inno Setup 6 script & WinGet packaging notes
assets/            SVG logos, .ico, manifest, and Win32 VERSIONINFO resource
```

---

## Security & Contributing

- Security model, privilege separation, and vulnerability reporting: **[SECURITY.md](SECURITY.md)**
- Privacy & data handling policy: **[PRIVACY.md](PRIVACY.md)**
- Contribution guide and PR checklist: **[CONTRIBUTING.md](CONTRIBUTING.md)**
- Release history: **[CHANGELOG.md](CHANGELOG.md)**
- Full pre-1.0 development history & iteration archive: **[akm2006/larp-dev](https://github.com/akm2006/larp-dev)**

---

## License & Third-Party Notices

- **LARP** source code is licensed under the **[MIT License](LICENSE)**.
- **`drivers/amd64/wireguard.dll`** and **`drivers/amd64/wintun.dll`** are prebuilt binaries distributed unmodified and loaded strictly via their Permitted APIs under WireGuard LLC's licenses: [WIREGUARD-PREBUILT-LICENSE.txt](drivers/WIREGUARD-PREBUILT-LICENSE.txt) and [WINTUN-PREBUILT-LICENSE.txt](drivers/WINTUN-PREBUILT-LICENSE.txt).
- Optional headless engines downloaded on demand by the user (**OpenVPN** — GPLv2, **AmneziaWG** — GPLv2, **`sing-box`** — GPLv3 with additional terms) are **not** bundled with or linked into `larp.exe` and remain governed by their respective upstream licenses.
- LARP is an independent open-source project and is **not** affiliated with or endorsed by WireGuard LLC, Cloudflare, OpenVPN Inc., AmneziaWG, Proton AG, Mullvad, IVPN, or the `sing-box` maintainers.
