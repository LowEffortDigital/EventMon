# EventMon v2.5 — Comprehensive Feature Guide

**EventMon** is a native macOS and iOS diagnostic console and desktop HUD suite developed by **Low Effort Digital**. It combines the structured workflow of **Windows Event Viewer** with **macOS Unified Logging (`OSLog`)**, a **3-Column Interactive Event Flow Map**, **Diagnostic Crash Report Inspection**, and **Liquid Glass Desktop HUD Widgets**.

---

## 1. Navigation, Sortable/Resizable/Reorderable Columns & Collapsible Sidebar (`⌘S`)

- **Overview**: Executive summary featuring 60-second rolling throughput waveforms (`Events/sec`, `Errors/min`, and `Stacked Severity Rate`), clickable severity cards (`Critical`, `Error`, `Warning`, `Notice`, `Information`), 5 channel sparkline cards, recent critical/error spotlight, and top event-producing daemons.
- **Event Logs**: Full 12-column log explorer with sortable, resizable, and reorderable columns (`★`, `Level`, `Date and Time`, `Channel`, `Source / Process`, `PID`, `Event ID`, `Subsystem`, `Category`, `Thread`, `Computer`, `Operational Message`), customizable **Columns** popover, channel pills, multi-select severity filter pills, time-window selector (`Last 15m`, `Last 30m`, `Last 1h`, `All Buffered`), 1-click process/subsystem isolation, bookmarking (`★`), bulk JSON/CSV/XML export, and bottom split inspector (`General`, `Windows <Event> XML`, `Unified Log JSON`).
- **Event Flow Map**: Interactive 3-column Bezier curve topology connecting `Processes & Daemons` → `Unified Log Subsystems` → `Severity & Alert Clusters`, plus an expandable `Subsystem Hierarchy Tree` view.
- **Crash Reports**: Master-detail inspector for `~/Library/Logs/DiagnosticReports` and `/Library/Logs/DiagnosticReports` (`.ips`, `.crash`, `.spin`, `.diag`) classifying `Crash`, `Hang / Spin`, `Jetsam / High Memory`, and `EXC_GUARD / Sandbox Fault` reports with symbolicated thread backtraces and loaded `Binary Images` tables.
- **Custom Views**: Windows Event Viewer-style saved filter views (`Administrative Events`, `Security & TCC Audit Trail`, `Kernel, IOKit & Hardware Alerts`, `Network & DNS Anomalies`), user-created multi-rule custom views, and `Bookmarked Events`.
- **Settings**: 5 segmented configuration panels (`General`, `Menu Bar`, `Widgets`, `Display`, `Behaviours`).

---

## 2. Theming, Monograms & Per-Channel Accents

- **9 Studio Themes**: `Dark Mode`, `Light Mode`, `Brand Purple`, `Hot Pink`, `Amber Gold`, `Cyber Cyan`, `Emerald Green`, `Monochrome`, and `Follow System`.
- **Suite Monograms**: Switch seamlessly between `EM`, `EE`, and `LE` across app chrome, menu bar, About sheet, and desktop HUDs.
- **Per-Channel Custom Colors**: Customize the accent color independently for `System`, `Application`, `Security`, `Kernel`, and `Network`.
- **Dynamic Alert Thresholds**: Configure Amber Warning and Red Critical thresholds for `Events/sec` and `Errors/min`.

---

## 3. Floating Desktop HUD Widgets, Visual Gallery & Custom HUD Studio

- **Built-in Desktop HUDs**:
  1. `All-in-One Event HUD`
  2. `Live Event Ticker HUD`
  3. `Error & Fault Monitor HUD`
  4. `Security & TCC Audit HUD`
- **Visual Widget Gallery**: 6 live card previews (`Event Activity`, `Errors & Warnings`, `Severity Mix`, `System Events`, `Security Events`, `Network Events`) with 1-click `Add Widget`.
- **Custom Modular HUD Studio**: Dual `Classic` and `Cards` presentations, 5 target scopes, 8 card graph styles, 3 summary modes, 3 scaling modes, tabbed `Main Items` / `Header` / `Footer` token designer, 10 font families, 4 surface background modes, 30-step Undo, and Copy Widget.
- **Menu Bar Item Designer**: Choose a preset or compose a custom sequence of live telemetry, monogram, `$ENV`, and timestamp tokens.

---

## 4. Software Updates & Zero Telemetry Capture

- **GitHub Releases Update Checker**: Queries `LowEffortDigital/EventMon` for new releases on demand or startup.
- **Zero Telemetry Capture**: 100% local log inspection with zero usage telemetry, zero analytics beacons, and zero tracking.
