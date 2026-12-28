# Changelog

All notable changes to **NetFlow** will be documented in this file.

## [1.4.0] - 2026-12-28

### Added
- **Active Threat Defense & IP-to-Domain Resolution**:
  - Passive IP-to-domain attribution (Clash/Mihomo proxy, TLS SNI/certificate inspection, DNS cache & PTR fallback) with configurable resolution sources and domain-first display across App Inspector and Live Connections.
  - Real-time behavioral threat engine: 60-second secret-read + public-outbound exfiltration correlation, LOLBins & credential-phishing command detection, white-site exfil sink alerts, C2 periodic beaconing detection, self-signed/anomalous TLS certificate checks, and persistence tamper monitoring (`LaunchAgents`, shell profiles, `authorized_keys`, `/etc/hosts`).
- **3-Tier Privacy Alert Severity & Non-Intrusive Popup Gating**:
  - Classifies secret-access events into **High** (Always-On-Top popup + sound), **Warning**, and **Info** (quietly recorded in Privacy & Secrets while keeping 60-second outbound exfiltration correlation armed).
  - High-severity popups are reserved for correlated exfiltration, active outbound traffic, explicit harvesting commands, suspicious paths (`/tmp`, `Downloads`), generic script/downloader runtimes, high-value credential stores (Keychain, browser secrets, wallets, custom paths), and unverified binaries reading SSH private keys.
- **Per-App Surgical Path Trust & Unified Trust Center**:
  - One-click **Trust Path** and **Trust Folder** directly from Privacy Alert popups and the Privacy feed, bound strictly to the specific app identity with anti-spoofing path validation.
  - Unified **Trust & Whitelist Center** in Settings to inspect and manage trusted apps, per-app IP/CIDR rules, and per-app sensitive path rules in one place.
- **Double-Click Menu Bar / Tray to Open Main Dashboard**:
  - Single-click continues to toggle the quick flyout panel; double-clicking the menu bar / system tray icon opens and focuses (or restores from minimized) the main dashboard cleanly with zero flyout flicker.

### Changed
- **Flat Columnar Alert Feeds & Live vs. Exited Process Visual Grammar**:
  - Distilled Security and Privacy alert lists into calm, scannable 4-column hairline tables with consistent progressive-disclosure `Control ▾` drawers.
  - Unified live (solid status dot, active controls) vs. exited (hollow muted ring, `Exited` tag, graceful dismiss/auto-kill) process states across Security, Privacy, and App Inspector views.

### Fixed
- **Short-Lived Built-In CLI Privacy False Positives**: Prevented millisecond short-lived legitimate CLIs (`kubectl`, `ssh`, `git`, `aws`, `docker`, `gh`, `gpg`, `npm`, `gcloud`) that exit before `fs_usage` PID resolution from triggering false-positive unexpected-accessor popups, while keeping spoofed `/tmp/*` binaries strictly blocked.
- **Privileged Process Liveness Checks**: Treated `EPERM` / `ACCESS_DENIED` as alive when checking root and privileged helper processes so active system processes are never mislabeled as exited.

## [1.3.0] - 2026-12-26

### Added
- **Full Native Windows Support (x64 & ARM64)**:
  - Pure-Go Win32 IP Helper API telemetry (`GetExtendedTcpTable`, `GetExtendedUdpTable`, `GetIfTable2`, `GetBestInterface`, TCP EStats + non-admin I/O attribution).
  - Reversible process freeze/unfreeze via `NtSuspendProcess` / `NtResumeProcess`, Windows Defender Firewall IP blocking (`netsh advfirewall`) with single UAC elevation, and Clash / Mihomo proxy controller sync.
  - Native Windows title bar, tray icon, top-anchored floating flyout, Explorer file reveal, and Windows system alert sounds.
  - Native NSIS installer (`netflow-setup-1.3.0-*.exe`) and portable `.zip` packages.
- **Full Native Linux Support (amd64 & arm64)**:
  - Zero-fork `/proc` process forensics and `/proc/net/*` + `ss -tinp` live traffic telemetry.
  - `nftables` / `iptables` + `ss -K` firewall IP blocking, `pkexec` & passwordless Domain Shield helper support, and zero-root `inotify` Tier-2 Privacy Guard.
  - Native `.deb` (Debian/Ubuntu), `.rpm` (Fedora/RHEL), and `.tar.gz` (with `install.sh`) distribution packages.
- **Cross-Platform UI & System Polish**: Unified cross-platform clipboard, file reveal (Finder / Explorer / `xdg-open`), platform-native alert sounds, and localized platform labels across EN / 中文.

## [1.2.0] - 2026-12-26

### Added
- **Production Domain Shield (Anti-Mistake Production Guard)**:
  - One-click domain blocking & instant restoration using a managed `/etc/hosts` block (`0.0.0.0` / `::` + macOS DNS cache flush) paired with an isolated macOS `pf` anchor (`com.netflow.domainshield`) and automatic shared-gateway IP protection so blocking one domain never breaks sibling services on the same ingress IP.
  - **Automatic Clash / Mihomo Proxy Sync**: Detects running local Mihomo / Clash controllers and hot-injects in-memory `DOMAIN,<host>,REJECT` rules (without touching `config.yaml` on disk) while severing matching active proxy connections, ensuring proxied browsers are blocked immediately.
  - **Minimal-Privilege Passwordless Toggle**: Optional one-time authorized `root:wheel` helper (`/usr/local/libexec/netflow-domain-shield` + `visudo`-validated `/etc/sudoers.d/netflow-domain-shield`) enabling zero-prompt one-click Lock, Permanent Unblock, and automatic background re-lock on timed unblock expiry.
  - **Domain Groups, Batch Paste & JSON Import/Export**: Organize production domains by group, paste bare domains or full URLs, toggle individual groups/domains, and choose either 1-click Permanent Unblock (default) or Timed Auto-Relock (`5m` / `15m` / `30m`).
- **Redesigned Dual-Mode Menubar Flyout**: Added a native Traffic / Domain Shield segmented switcher with a top quick-lock strip, inline quick-add domain input, per-group/domain toggles, inline confirmation toast, and right-click Domain Shield submenu.
- **2-Tier Privacy & Secret Access Protection**: Dedicated **Privacy & Secrets** sidebar tab and real-time `fs_usage` kernel file-read monitor + zero-root open-FD scanner protecting SSH keys, cloud credentials, Keychain, browser secrets, and custom user paths, complete with parent app, workload summary, exec path, and exited TID forensics.
- **Fine-Grained Per-App IP / CIDR Whitelisting & Non-Destructive Controls**: Trust individual destination IPs or `/24` / `/64` subnets per app directly from alert popups, App Inspector, and Settings; freeze/unfreeze processes (`SIGSTOP`/`SIGCONT`) and manage reversible `pf` IP blocks.

### Changed
- **Strictly Separated Network Security vs. Privacy Alerts & Distinct Alert Popups**: Removed duplicate privacy alerts from the Security tab (with independent Mark Read / Clear actions), and redesigned floating alert popups with distinct visual identities — Crimson Vault (file-first, `Basso.aiff`) for Privacy/Secret alerts vs. Warm Amber Telemetry (volume & threshold gauge-first, `Sosumi.aiff`) for Sustained Upload alerts.
- **Obsidian Titanium macOS App Icon**: Replaced the previous bright gradient icon with a matte space-black titanium & brushed silver shield-pulse icon with standard macOS continuous squircle geometry.
- **Redesigned App Inspector Header**: Upgraded to a clean two-tier card layout with full-width app identity, unified action bar, and improved generic app icon (`macwindow`), eliminating title truncation and floating button misalignment.

### Fixed
- **macOS `pfctl` Rule-Order Compliance**: Insert `com.netflow.domainshield` and `com.netflow.block` anchors strictly after `scrub` / normalization rules when reloading the filter ruleset.
- **Privacy Guard `fs_usage` ThreadID/PID Resolution**: Fixed TID/PID mismatch and filtered benign Apple Keychain daemons.

## [1.1.0] - 2026-12-25

### Added
- **Signed In-App Automatic Updates**: Integrated MyGo's native Ed25519 + SHA-256 verified auto-updater (`bsdiff` delta updates, automatic rollback detection, one-click Download & Install + Relaunch) with GitHub Releases fallback, startup quiet check, sidebar update pill, Software Update dialog, Settings toggle (auto-check & pre-release channel), and menu bar "Check for Updates…" action.
- **Zero-Fork Process Forensics & Identity Inspector**: Native macOS `sysctl KERN_PROCARGS2` + `proc_pidinfo` inspection showing workload badges (JVM / Node / Python / Go / Docker), human-readable runtime summaries, working directory, copyable command line, and live PID tags in the App Inspector.
- **Safe Listening-Port Process Termination**: Two-step inline "End Process" confirmation directly in Security Events and Live Connections to inspect and terminate unexpected listening port processes (with system PID protection).
- **Security Events Search, Filters & Pagination**: Instant keyword search, severity/unread filter pills, and paginated alert browsing.
- **Configurable Menu Bar Sparkline Window**: Switch the menu bar mini curve window between `5m`, `15m`, `1h`, and `24h` in Settings or via the tray right-click menu.
- **Direct Numeric Threshold Inputs**: Synchronized `NumberInput` fields alongside sliders for Sustained Upload (MB) and Upload Spike (MB/s) thresholds.

### Fixed
- **Loopback Burst Upload False Alerts**: Fixed misattribution of mid-tick closed loopback sockets (e.g., Electron/Squirrel IPC bursts) to public upload counters, and enforced external remote destination checks before triggering sustained upload popups.

## [1.0.0] - 2026-12-25

### Added
- **Pure-Go macOS Native UI**: Built with MyGo (`v1.0.0-beta.15`, `CGO_ENABLED=0`, Metal-accelerated, zero Electron / zero WebView).
- **Transparent Menu Bar & Non-Activating Flyout**: `63pt` fixed 3-digit width Retina `@2x` menu bar indicator with a 1-hour dual-channel sparkline and stacked `▲/▼` rates; translucent floating flyout panel that never activates or pulls the main dashboard to the front.
- **High-Efficiency Telemetry Engine**: Pure-Go `libproc` PID resolution (~5 µs/lookup, zero `ps` forks), streaming `nettop` delta collector with blocking stdin pipe (<0.5% idle CPU), adaptive `lsof` inspection, BSD `vis(3)` UTF-8 name decoding, and Clash / Surge / Mihomo `198.18.0.0/15` TUN proxy relay deduplication.
- **Grafana-Style Interactive Charts & Time Filtering**: Quick range presets (`5m`, `15m`, `1h`, `Today`, `24h`, `7d`, `30d`), custom calendar + hour picker, mouse drag-to-zoom with zoom history stack, and double-click zoom-out.
- **Per-Application Destination Inspector & Loopback Filter**: Groups Helper subprocesses under `.app` bundles, breaks down upload/download destinations by `IP:Port`, service, and zone, and offers one-click `127.0.0.1 / ::1` loopback filtering and app hiding.
- **Sustained High Upload (>100 MB) Alert & One-Click Interception**: Floating Always-On-Top alert popup with macOS sound cue, one-click process termination, reversible `SIGSTOP`/`SIGCONT` process freeze, and macOS `pf` firewall IP blocking (`com.netflow.block` anchor).
- **Bilingual Localization (EN / 简体中文)**: Real-time toolbar & Settings language switcher covering Dashboard, Menubar Flyout, Alert Popup, and tray menus, persisted in `settings.json`.
- **Multi-Resolution Local Archive & CSV Export**: Bounded 15m (1s) / 48h (1m) / 30d (1h) storage with atomic persistence and UTF-8 BOM CSV export.
