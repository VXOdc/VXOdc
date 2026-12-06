<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nookorgni-labs-logo-dark.png">
  <img alt="Nookorgni Labs" src="assets/nookorgni-labs-logo-light.png" width="420">
</picture>

### Private, on-device productivity apps for the Mac.

Native. Fast. No accounts. No telemetry. Your data stays on your computer.

</div>

---

## About

**Nookorgni Labs** is an independent studio building private, on-device productivity and utility apps for the Mac.

Our apps are native, quick to open, and designed to stay out of your way. Some are small tools that live in your menu bar and notch. Others are larger apps for capturing, searching, and organizing what you do each day.

We build around one rule: **your data belongs on your computer.** You shouldn't have to trade your privacy for a useful tool.

## Principles

- **Private by default.** No accounts, no analytics, no tracking. Where an app needs more access, it asks, and it explains why.
- **Local first.** Your data is stored on your Mac. Where AI is involved, we design it to run on-device.
- **Native and light.** Built with Swift, SwiftUI, and AppKit, so apps feel like part of macOS and stay easy on battery and memory.
- **Open.** We build in the open and welcome feedback and contributions.
- **Honest.** If an app needs the network or a private system API, we say so in plain words.

## Apps

### Nookorgni

A notch and menu bar companion for MacBooks.

| Feature | What it does |
| --- | --- |
| Now Playing | Shows the current track with playback controls and artwork |
| Timers and stopwatch | Countdowns with a notification and optional sound |
| System monitor | CPU, memory, network, and battery, sampled locally |
| Hover or click | Expand the notch on hover, or switch to click-to-open |
| Launch at login | Starts with your Mac if you want it to |

**Requirements:** macOS 14 or later, Apple silicon.

**Privacy:** No accounts, no telemetry, and no network requests. Now Playing information is read through the system's media bridge on your own Mac.

> **Download:** See the latest release in the Nookorgni repository. <!-- TODO: add the repository link -->

---

### Nookorgni Notch

An original notch overlay for MacBook that turns the camera housing into a compact, interactive screen-edge display—staying invisible and click-through until something needs attention.

| Capability | What it does |
| --- | --- |
| Live Notch Peeks | Compact indicators for media playback (album art + live equalizer), countdown timers, volume/brightness HUDs, and lock state |
| Hover Panel | Expands into **Music**, **System**, **Timers** (countdown, stopwatch, Pomodoro), **Notes**, **Tasks**, **Clipboard** (in-memory text history), and **Shelf** (temporary file staging & AirDrop) |
| URL Scheme (`nookorgni://`) | Drive timers, breaks, and notes via `nookorgni://timer?minutes=10`, `nookorgni://break`, and `nookorgni://note?text=...` |
| Menu Bar & Launch | Lives in the menu bar with no Dock icon; supports hiding/showing the overlay, haptics, module visibility, and LaunchAgent login setup |

**Requirements:** macOS 14 or later (built-in notched MacBook display; falls back to a floating pill below the menu bar on external displays). Xcode is only needed to build from source (`bash build-and-make-dmg.sh` or `MacBookNotchApp.xcodeproj`).

**Privacy & Notes:** No network requests, accounts, analytics, or update mechanism. Notes and tasks are stored in `UserDefaults`; clipboard history and shelf items stay in memory only and clear on quit. Because the build is ad-hoc signed rather than notarized, first launch may require **right-click → Open**.

> **Download:** Included as `Nookorgni Notch.dmg` in the Nookorgni Notch repository. <!-- TODO: add the repository link -->

---

<!-- TODO: Add additional Nookorgni Labs apps here as they are published -->

<div align="center">

Made for the Mac by **Nookorgni Labs**.

</div>
