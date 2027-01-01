<div align="center">

<img src="assets/icon.png" width="96" alt="VimPilot App Icon" />

# VimPilot

**瞬键 · Fly through macOS without touching your mouse.**

Native Vim-first keyboard navigation, smooth scrolling & window tiling for macOS.

**English** | [简体中文](README.zh-CN.md)

[![Platform](https://img.shields.io/badge/macOS-14%2B%20Universal-0B0D10?style=flat-square&logo=apple&logoColor=white)](https://github.com/yuhuibin/VimPilot/releases/latest)
[![Built with](https://img.shields.io/badge/Built%20with-Pure%20Native%20Swift-F05138?style=flat-square&logo=swift&logoColor=white)](https://github.com/yuhuibin/VimPilot)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20%26%20Offline-9FEF00?style=flat-square&labelColor=0B0D10)](https://github.com/yuhuibin/VimPilot#100-local--private)
[![Release](https://img.shields.io/badge/Early%20Access-v0.1.1-blue?style=flat-square)](https://github.com/yuhuibin/VimPilot/releases/latest)
[![Download](https://img.shields.io/badge/Download-Latest%20Release-9FEF00?style=flat-square&logo=github&logoColor=0B0D10&labelColor=9FEF00)](https://github.com/yuhuibin/VimPilot/releases/latest)

</div>

<p align="center">
  <img src="assets/hero-banner.jpg" alt="VimPilot Hero Banner" width="100%" />
</p>

> **Early Access Preview (v0.1.1)** — VimPilot (瞬键) is a lightweight, zero-dependency macOS menu bar utility built for people who live on the keyboard. This repository hosts the official preview builds, visual guide, and feedback hub.

---

## Why VimPilot?

Modern desktop apps bury actions behind tiny icons, nested menus, and endless scrolling. VimPilot puts a fast, predictable Vim-style layer across **all** of macOS — click any button, glide through any feed, and tile any window without lifting your hands from the home row.

<p align="center">
  <img src="assets/feature-bento.jpg" alt="VimPilot Core Features: Hint Click, Vim Scroll, Window Tile" width="100%" />
</p>

### Core Features

- **Single-Key Hint Clicking**
  - Press `F` directly when unfocused (or `Control-;` anytime) to reveal crisp keyboard hints over every button, link, tab, menu item, and macOS notification card.
  - **Vim-style mode toggle**: Tap `Esc` in non-terminal inputs (or gently tap `⌘` anywhere, including terminals & IDEs) to drop into VimPilot mode.
  - **Auto-learning shortcuts**: Your top 3 most-used controls per window context automatically graduate to single-letter home-row hints (`F`, `J`, `D`) after 3 clicks — zero manual configuration.
  - **Smart grid fallback**: Even when an app lacks Accessibility metadata, VimPilot seamlessly falls back to a clean clickable grid.
- **Smooth Vim Scrolling**
  - Scroll effortlessly with `J`/`K` (step), `D`/`U` (1/3 page), `Shift-D`/`U` (full page), and `T`/`B` (top/bottom) with crisp deceleration animation.
  - Press `Tab` / `Shift-Tab` to jump between nested scrollable regions — highlighted with a clean `#9FEF00` border and zero visual clutter.
  - Optional independent **mouse wheel direction reversal** that preserves native trackpad and Magic Mouse gestures.
- **Instant Window Tiling**
  - Press `Option-R` to enter tiling mode: `H`/`L`/`K`/`J` for halves, `Y`/`O`/`U`/`I` for quarters, `F` to maximize, `C` to center.
  - Fine-tune with `W`/`A`/`S`/`D` nudge, `Shift-H`/`L`/`K`/`J` resize, arrow keys / `Space` to throw across monitors, and `[` / `]` to undo/redo window layouts.
- **Built-in Keyboard Analytics**
  - A native 7-day hourly chart compares VimPilot actions vs. mouse clicks and scrolls, breaking down your **keyboard replacement rate** per app so you can spot workflows worth automating.
- **100% Local & Private**
  - Pure native Swift + Apple public Accessibility & CoreGraphics APIs.
  - **No screen recording permission. No screenshots. No network requests. No telemetry.**
  - Password fields are always skipped — VimPilot never reads your keystrokes or secrets.

---

## Shortcut Cheat Sheet

| Mode | Shortcut | Action |
| :--- | :--- | :--- |
| **Hint Click** | `F` (unfocused) / `Control-;` | Show clickable hint badges |
| **Mode Toggle** | Tap `⌘` / `Esc` (in inputs) | Enter or exit VimPilot mode (`I` / `Q` to return) |
| **Vim Scroll** | `J` / `K` or `↓` / `↑` | Smooth step scroll down / up (`Shift` for 4× speed) |
| **Page Scroll** | `D` / `U` (`Shift-D` / `U`) | Scroll ⅓ page (or full page) |
| **Scroll Jump** | `T` / `B` | Jump to top / bottom of region |
| **Scroll Region** | `Tab` / `Shift-Tab` | Switch between scrollable regions |
| **Window Tile** | `Option-R` | Enter tiling mode (`H/L/K/J` halves, `Y/O/U/I` corners, `F` max, `C` center) |
| **Monitor Move** | `←` / `→` / `↑` / `↓` / `Space` | Move window to another display (in tiling mode) |
| **Layout History** | `[` / `]` | Undo / redo window size & position (in tiling mode) |

*(All global shortcuts, accent colors, hint characters, font size, and per-app exclusions are customizable in Settings.)*

---

## Installation (Early Access v0.1.1)

### Requirements
- **Apple Silicon & Intel** Mac (Universal binary: `arm64` + `x86_64`)
- **macOS 14.0+** (Sonoma or later)

### Download & Setup

1. Download the latest **`VimPilot-v0.1.1-universal.dmg`** (or `.zip`) from [**GitHub Releases**](https://github.com/yuhuibin/VimPilot/releases/latest).
2. Drag **`VimPilot.app`** into your `/Applications` folder.
3. Because this early-access preview is **not yet notarized** with an Apple Developer ID, run this once in Terminal if macOS Gatekeeper blocks launch:
   ```sh
   xattr -cr /Applications/VimPilot.app
   ```
4. Launch **VimPilot** and grant Accessibility permission:
   1. Click the panda menu bar icon.
   2. Choose **Grant Accessibility Permission…** and enable **VimPilot** in **System Settings → Privacy & Security → Accessibility**.
   3. Return to the menu bar and select **Re-enable** (try pressing `F` or `Control-;` in any window!).

> Verify download integrity anytime using `SHA256SUMS.txt` attached to each release.

---

## Feedback & Community

We're actively improving **VimPilot** — your real-world feedback and workflows help shape every release.

- **[Share Feedback & Feature Requests](https://github.com/yuhuibin/VimPilot/issues/new?template=feedback.md)** — Tell us what worked great, what slowed you down, and what features you'd love to see next.
- **[Report App Compatibility](https://github.com/yuhuibin/VimPilot/issues/new?template=app-compatibility.md)** — Found an app where hints, scrolling, or tiling behaves unexpectedly? Let us know!

---

## License

Copyright © 2026 yuhuibin. Released as a **free Early Access Preview** for personal evaluation. See [LICENSE](LICENSE) for terms.
