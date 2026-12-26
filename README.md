# NetFlow — Native Network Security & Traffic Monitor

<p align="center">
  <img src="resources/icon.png" alt="NetFlow Icon" width="96" height="96" />
</p>

<p align="center">
  <strong>A lightweight, GPU-accelerated, native network traffic &amp; security monitor for macOS, Windows, and Linux</strong><br/>
  Zero Electron, zero WebView.
</p>

<p align="center">
  <strong>English</strong> ·
  <a href="README_CN.md"><strong>简体中文</strong></a> ·
  <a href="https://github.com/jeanlyn/netflow/releases"><strong>Downloads</strong></a> ·
  <a href="CHANGELOG.md"><strong>Changelog</strong></a>
</p>

<p align="center">
  <a href="https://github.com/jeanlyn/netflow/releases"><img src="https://img.shields.io/github/v/release/jeanlyn/netflow?style=flat-square&color=0284c7" alt="Release" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-06b6d4?style=flat-square" alt="Cross-Platform" />
  <img src="https://img.shields.io/badge/UI-EN%20%7C%20%E4%B8%AD%E6%96%87-7c3aed?style=flat-square" alt="Bilingual UI" />
</p>

> This repository hosts official **NetFlow** releases, documentation, and issue tracking.

---

## Preview

<p align="center">
  <img src="docs/screenshots/overview-dark.png" alt="NetFlow Overview Dashboard" width="100%" />
</p>

<p align="center">
  <img src="docs/screenshots/menubar-strip.png" alt="Transparent macOS Menu Bar 1-Hour Sparkline + Fixed 3-Digit Stacked Rates" height="44" />
</p>

> Rendered natively on macOS Metal — ~11 MB standalone app bundle, `< 0.5%` idle CPU, zero Electron / Chromium overhead, and transparent Retina `@2x` menu bar telemetry with a 1-hour sparkline and jitter-free 3-digit stacked rates.

---

## Key Highlights

- **Ultra-Low-Overhead Native Engine**: Zero `ps` forks, streaming `nettop` telemetry with adaptive inspection, and Clash / Surge / Mihomo `198.18.0.0/15` TUN relay deduplication so traffic totals match real `en0` counters.
- **Production Domain Shield**: One-click domain blocking & restoration with `/etc/hosts`, isolated macOS `pf` anchor, and live Clash / Mihomo rule sync to prevent accidental production changes.
- **2-Tier Privacy & Secret Access Protection**: Real-time monitoring for sensitive file reads (SSH keys, cloud credentials, Keychain, browser secrets, and custom paths) with parent-app forensics.
- **Transparent Menu Bar & Non-Activating Flyout**: Compact `63pt` Retina menu bar widget with a dual-channel sparkline and fixed 3-digit stacked `▲/▼` rates. Clicking opens a translucent floating flyout (Traffic / Domain Shield dual-mode) without pulling the main window forward.
- **Grafana-Style Drag-to-Zoom & Fast Time Filtering**: Quick presets (`5m`, `15m`, `1h`, `Today`, `24h`, `7d`, `30d`), custom calendar + hour range picker, and mouse drag-to-zoom directly on traffic curves.
- **Sustained >100 MB Upload Alert & One-Click Intercept**: Always-On-Top alert popup when an untrusted app uploads heavily to external endpoints — with Kill Process, reversible Freeze (`SIGSTOP`/`SIGCONT`), per-app IP/CIDR whitelisting, and macOS `pf` Firewall IP Block.
- **Signed In-App Auto-Updates & Bilingual UI (EN / 简体中文)**: Ed25519 + SHA-256 verified delta updates right inside NetFlow, plus real-time `EN / 中文` switching and Light/Dark adaptive themes.

---

## Screenshots

<table>
  <tr>
    <td width="64%" valign="top">
      <p align="center"><strong>Applications Leaderboard &amp; Destination Inspector (Light)</strong></p>
      <img src="docs/screenshots/apps-inspector.png" alt="Applications Leaderboard and Destination Inspector" width="100%" />
    </td>
    <td width="36%" valign="top">
      <p align="center"><strong>Menu Bar Flyout (Dark)</strong></p>
      <img src="docs/screenshots/menubar-flyout.png" alt="Menu Bar Flyout" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="64%" valign="top">
      <p align="center"><strong>Security Events &amp; Live Connections</strong></p>
      <img src="docs/screenshots/security-alerts.png" alt="Security Events and Live Connections" width="100%" />
    </td>
    <td width="36%" valign="top">
      <p align="center"><strong>Sustained Upload Alert Popup</strong></p>
      <img src="docs/screenshots/upload-alert-popup.png" alt="Sustained High Upload Alert Popup" width="100%" />
    </td>
  </tr>
</table>

---

## Download & Install

Download the latest release from [**GitHub Releases**](https://github.com/jeanlyn/netflow/releases):

- **macOS (Apple Silicon / Intel)**: `netflow-<version>-arm64.dmg` / `netflow-<version>-amd64.dmg` (or `NetFlow-v<version>-macos-*.app.zip`)
- **Windows (x64 / ARM64)**: `netflow-setup-<version>-amd64.exe` / `netflow-setup-<version>-arm64.exe` (installer) or `NetFlow-v<version>-windows-*-portable.zip` (portable)
- **Linux (amd64 / arm64)**: `.deb` (Debian/Ubuntu), `.rpm` (Fedora/RHEL), or `netflow-<version>-linux-*.tar.gz` (includes `install.sh`)

Verify downloads anytime against `SHA256SUMS.txt`.

### macOS Gatekeeper Note

Because releases are ad-hoc signed without Apple Developer notarization, macOS Gatekeeper may show *"Apple could not verify 'NetFlow' is free of malware"* on first launch.

**Option 1 — Terminal (Recommended, one command):**
Drag `NetFlow.app` to `/Applications`, then run:
```bash
xattr -cr /Applications/NetFlow.app
```

**Option 2 — System Settings (No Terminal required):**
1. Double-click `NetFlow.app` once, then click **Done** on the warning dialog.
2. Open **System Settings → Privacy & Security** (**系统设置 → 隐私与安全性**).
3. Scroll to **Security**, find *"NetFlow was blocked to protect your Mac"*, and click **Open Anyway** (**仍要打开**).
4. Confirm with Touch ID or your password — subsequent launches open normally.

---

## Local Data Storage

All telemetry stays 100% local under `~/Library/Application Support/NetFlow/`:

| File | Purpose | Retention / Typical Size |
| --- | --- | --- |
| `history.json` | Multi-resolution traffic archive (`1m` buckets for 48h incl. destinations; `1h` buckets for 30d) | Auto-pruned (~5–15 MB cap) |
| `settings.json` | Language, theme, menu bar style, sampling interval, hidden apps, security rules | < 4 KB |
| `exports/*.csv` | On-demand UTF-8 BOM CSV reports exported by the user | User-triggered |
