# EventMon v2.5.0 (`EM`) — Rust + Tauri v2 Native Suite

**Rust + Tauri v2 Unified Log Explorer, Crash Forensics, Correlation Map & Live Event HUD Suite — by [Low Effort Digital](https://loweffort.digital).**

EventMon v2.5.0 upgrades to a unified Rust + Tauri v2 native engine across macOS and iOS—combining a ~4.8 MB native binary and <5ms cold seed with 5-channel macOS Unified Log (`log show`) + DiagnosticReports `.ips`/`.crash` forensics, 3-column Process -> Subsystem -> Category correlation maps, Windows Event XML & JSON inspectors, saved filter views, and full custom desktop HUD studio parity (tabbed Main/Header/Footer designer, 12 card styles, magnetic 16pt desktop grid snapping, Dock-free accessory mode, and Low Effort Suite theme sync).

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/EventMon/releases/latest/download/EventMon.dmg](https://github.com/LowEffortDigital/EventMon/releases/latest/download/EventMon.dmg)
- **All Releases**: [https://github.com/LowEffortDigital/EventMon/releases](https://github.com/LowEffortDigital/EventMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/eventmon.html](https://loweffort.digital/eventmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 50)

- **Unified Rust + Tauri v2 Architecture**: Re-engineered with a shared native Rust core (`rustc 1.100`, `tauri v2`, Mach/BSD/POSIX C FFI) targeting both **macOS 14+** and **iOS / iPadOS 16+** from a single high-performance codebase.
- **Ultra-Lightweight Footprint**: Native release binary reduced to ~5–9 MB with sub-millisecond IPC, minimal RSS footprint, and near-zero idle CPU overhead.
- **Desktop HUD & Multi-Monitor Parity**: Borderless Liquid Glass desktop HUD windows with `kCGDesktopIconWindowLevel + 2` wallpaper pinning or `NSFloatingWindowLevel` always-on-top mode, magnetic `16pt` desktop grid snapping (`18pt` screen margin), click-through support, and Dock-free accessory mode (`NSApplicationActivationPolicyAccessory`).
- **Low Effort Suite Style Sync**: Instant cross-app synchronization (`~/Library/Application Support/LowEffortSuite/theme_sync.json`) of 9 Studio Color Themes, custom accent swatches, suite monograms (`PM`, `EM`, `VM`, `WM`), and HUD opacity across **PerfMon**, **EventMon**, **VolMon**, and **WebMon**.

---

## Highlighted Capabilities

- **Rust + Tauri v2 Native Engine**
- **~4.8 MB Binary & <5ms Cold Seed**
- **macOS & iOS Native Parity**
- **5-Channel Unified Log Explorer**
- **Crash & .ips Forensics Inspector**
- **3-Column Event Correlation Map**
- **Windows Event XML + JSON + CSV**
- **1-Click Process Isolation**
- **Saved Custom Filter Views**
- **Visual Widget Gallery**
- **12 Event Card & Graph Styles**
- **Tabbed Main/Header/Footer Studio**
- **Magnetic 16pt Desktop Grid Snap**
- **Menu Bar Builder (EM Icon)**
- **Low Effort Suite Theme Sync**
- **Zero External Telemetry**

---

## Privacy & License

- **100% On-Device Execution**: Zero cloud accounts required, zero third-party analytics SDKs, and zero PII harvesting. See [PRIVACY.md](PRIVACY.md) and [FEATURE_GUIDE.md](FEATURE_GUIDE.md).
- Licensed under the [MIT License](LICENSE) — Copyright © 2026 Low Effort Design Studios / Low Effort Digital.
