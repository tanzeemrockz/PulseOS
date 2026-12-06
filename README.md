# PulseOS

A lightweight, custom Linux distribution built around **Pulse Shell (`psh`)** as the default shell.

## Features
- **Default Shell:** `psh` (Pulse Shell) with `pulsefetch` on login
- **Base:** Alpine Linux (musl + BusyBox) — fast, minimal, ~80 MB bootable `.iso`
- **Cloud-Built:** Built automatically in GitHub Actions (no heavy local builds required)

## Building
Push to `main` or trigger the **Build PulseOS ISO** workflow in GitHub Actions, then download `pulseos-x86_64.iso` from the workflow artifacts or Releases.
