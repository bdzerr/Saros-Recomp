# Optional Native Dark Win32 Launcher for Saros PC Kit

> **Note:** This launcher is **completely optional** and does not replace or modify the default upstream launcher unless explicitly installed.

## Screenshots

### Play & Telemetry Overview
![Play & Telemetry Overview](screenshots/launcher-play.png)

### Graphics Settings (with DLSS Anti-Double-AA Lock)
![Graphics Settings](screenshots/launcher-graphics.png)

### Upscaling, Frame Generation & Hardware RT
![Upscaling & RT](screenshots/launcher-upscaling.png)

## Features
- **Native Win32 Host (`saros_launcher_host.cpp` + `play_saros_stub.cpp`):** Zero Edge browser chrome/branding, zero flashing CMD windows, single-instance focus, minimizes cleanly to the taskbar when Play is clicked.
- **Dark Theme UI (`modern_launcher.py` + `launcher_ui.html`):** 34 working options including:
  - Graphics Presets (`Low / Medium / High / Epic`) with automatic `Anti-Aliasing (Base)` lockout when DLSS 4 is active (`Handled by DLSS 4 — no double-AA`)
  - Full Upscaling & Frame Generation controls: toggle between `NVIDIA DLSS 4` and `Native / Linear (No DLSS — AMD / Intel)`, independent DLSS Quality Mode (`DLAA` through `Ultra Performance`), DLSS Model Preset letter (`A–K`), and `DLSS Frame Generation` (`2× with Reflex Boost` / `Off`) — automatically disables DLSS/FG controls when Native/Linear is selected
  - Display mode (`Exclusive Fullscreen / Windowed Borderless / Windowed`), resolution, refresh rate, FPS cap, V-Sync, HDR10
  - Input & QoL: True 1:1 Direct Mouse aiming, KBM / Xbox / DualSense button prompts, skip intro logos, game folder & save management
