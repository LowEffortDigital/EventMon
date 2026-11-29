# Privacy Policy — EventMon

**Last Updated:** November 2026  
**Developer:** Low Effort Digital ([loweffort.digital](https://loweffort.digital))

---

## 1. Local-First Log & Diagnostic Inspection

**EventMon** is a native macOS and iOS system log, unified event, and diagnostic crash report viewer. All system logs (`/usr/bin/log`, Mach host telemetry, and `DiagnosticReports`) are read, parsed, filtered, and correlated **100% locally on your device**.

EventMon **never** transmits your system log messages, crash reports, process names, usernames, file paths, or diagnostic payloads to any external server.

---

## 2. Zero Telemetry Capture

EventMon performs **zero telemetry capture**:
- No application launch counters, session timers, analytics SDKs, or usage tracking of any kind.
- No background beacons or telemetry headers.
- The only optional network request made by the application is checking GitHub Releases (`https://api.github.com/repos/LowEffortDigital/EventMon/releases/latest`) for software updates when **Automatically check for updates** or **Check for Updates** is invoked.

---

## 3. Contact

Questions about privacy or security? Contact us at `support@loweffort.digital` or open an issue at [github.com/LowEffortDigital/EventMon](https://github.com/LowEffortDigital/EventMon).
