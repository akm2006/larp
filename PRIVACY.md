# Privacy Policy

**Last updated:** December 20, 2026

**LARP** (*Lightweight Adaptive Routing Panel*) is an open-source, local-first Windows desktop utility published at [github.com/akm2006/larp](https://github.com/akm2006/larp).

## 1. Zero Telemetry or Tracking

LARP collects **no** analytics, telemetry, usage metrics, crash reports, advertising identifiers, or personal data. The project does **not** operate any developer-controlled backend servers or cloud accounts.

## 2. Local Storage & Credentials

All settings, routing rules, and imported credentials stay strictly on your device:

- **Per-user configuration (`%LOCALAPPDATA%\LARP\`):** Stores UI preferences, VPN pool metadata, Smart Routing rules, and diagnostic logs (`config.ini`, `vpn_pool.ini`, `adaptive_rules.ini`, `larp.log`). Private keys, pre-shared keys, and access tokens are never written to logs.
- **Privileged service data (`C:\ProgramData\LARP\`):** Restricted via Windows ACLs to `SYSTEM` and `Administrators` only. Stores imported VPN configuration files (`.conf`, `.ovpn`, `.wg`), Cloudflare WARP device registration credentials (`warp_account.ini`), and the ephemeral `sing-box` runtime configuration (`singbox.json`, which is generated when `LarpSingBox` starts and deleted immediately when it stops).
- **Sanitized diagnostics:** Using **Copy Diagnostics** automatically redacts IPv4 addresses, IPv6 addresses, VPN endpoints, and Wi-Fi SSIDs (`<REDACTED_IP>`, `<REDACTED_IPV6>`, `<REDACTED_SSID>`).

## 3. Routing, Proxy & DNS Handling

- **Normal Internet:** Leaves your default Windows network routes and DNS unchanged.
- **Cloudflare WARP / VPN Pool:** Routes device traffic through the tunnel you selected and applies that tunnel's configured DNS servers while active.
- **Smart Routing (PAC mode):** Runs a local loopback (`127.0.0.1`) HTTP/SOCKS5 proxy and `proxy.pac` file on your machine to route only matching browser/proxy-aware traffic according to your rules.
- **Smart Routing (`sing-box` TUN mode, optional):** Processes TCP, UDP, and DNS locally on-device using your configured Direct, WARP, and VPN rules when explicitly enabled.
- **Dynamic WFP Kill Switch & App Leak Lock:** Uses local Windows Filtering Platform dynamic rules (`FWPM_SESSION_FLAG_DYNAMIC`) to block unintended traffic while enabled; Windows automatically removes dynamic rules if the service stops or crashes.

## 4. Outbound Network Connections

LARP initiates outbound connections only for the features you enable or trigger:

- **Cloudflare WARP (only when enabled/used):** Registers an anonymous device and probes edge endpoints via `api.cloudflareclient.com` and Cloudflare WARP servers. Cloudflare's own privacy policy governs traffic routed through WARP.
- **Connection verification & captive-portal checks:** Queries `www.cloudflare.com/cdn-cgi/trace`, `1.1.1.1/cdn-cgi/trace`, `api.ipify.org`, `api64.ipify.org`, and `www.msftconnecttest.com/connecttest.txt` to display tunnel status, egress IP, and Wi-Fi captive-portal state.
- **Optional engine downloads (user-initiated only):** Downloads OpenVPN, AmneziaWG, `sing-box`, or Wintun installers directly from official upstream HTTPS release endpoints, verifying SHA-256 checksums and Windows Authenticode signatures before execution.
- **Manual update checks (user-initiated only):** Clicking **Check Updates** queries `https://api.github.com/repos/akm2006/larp/releases/latest` and compares version numbers locally.

When you route traffic through a third-party VPN configuration (`.conf`, `.ovpn`, `.wg`), that VPN provider's privacy policy governs traffic exiting their servers.

## 5. Data Deletion

- Uninstalling LARP (or running `larp.exe --uninstall`) removes LARP-managed Windows services, cleans up proxy settings, and restores backed-up service permissions.
- Deleting `%LOCALAPPDATA%\LARP` and `C:\ProgramData\LARP` permanently removes all locally stored configuration files, logs, and imported VPN profiles.

## 6. Contact

Questions or privacy concerns can be reported through [GitHub Issues](https://github.com/akm2006/larp/issues). Security vulnerabilities should be reported privately via **GitHub Security Advisories** as described in [SECURITY.md](SECURITY.md).
