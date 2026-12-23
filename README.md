# Notify Enhanced

[![Windhawk Catalog](https://img.shields.io/badge/Windhawk-notify--enhanced-58a6ff?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)](https://windhawk.net/mods/notify-enhanced)
[![Version](https://img.shields.io/badge/Version-1.2.0-a78bfa?style=flat-square&labelColor=0d1117)](notify-enhanced.wh.cpp)
[![License](https://img.shields.io/badge/License-GPL--3.0-34d399?style=flat-square&labelColor=0d1117)](https://www.gnu.org/licenses/gpl-3.0.html)

`v1.2.0` · `Windows 11 x64` · `Real-Time Liquid Glass` · `GPL-3.0`

A Dynamic Island-style notification notch for Windows 11 with real-time optical Liquid Glass, chromatic edge dispersion, Fresnel highlights, fluid spring physics, custom sounds, and multi-monitor targeting. The island stays hidden while idle and leaves Notification Center (`Win+N`) untouched.

> ### **TO DISMISS THE NOTIFICATION, RIGHT-CLICK THE NOTIFICATION.**
> The hover close button has been removed for a cleaner layout with full-width text.

## Previews

| Shape & Style | Preview |
| :--- | :---: |
| **Liquid Glass** — Expanded multi-line message | ![Liquid Glass - Expanded multi-line message](previews/liquid-glass-multiline.webp) |
| **Liquid Glass** — Compact single-line pill | ![Liquid Glass - Compact single-line pill](previews/liquid-glass-compact.webp) |
| **Floating pill** — iOS Dynamic Island | ![Floating pill - iOS Dynamic Island](previews/floating-pill-ios.webp) |
| **Floating pill** — macOS drop | ![Floating pill - macOS drop](previews/floating-pill-macos.webp) |
| **Attached notch** — iOS Dynamic Island | ![Attached notch - iOS Dynamic Island](previews/attached-notch-ios.webp) |
| **Attached notch** — macOS drop | ![Attached notch - macOS drop](previews/attached-notch-macos.webp) |

## Controls

| Action | Result |
| :--- | :--- |
| **Left-click** | Opens the app or link behind the notification (or dismisses only) |
| **Left-click, hold & drag** | Moves the tactile Liquid Glass specular highlight under your cursor |
| **Right-click anywhere** | Immediately dismisses the notification |
| **Hover** | Pauses auto-hide while reading |

## What's New in v1.2.0

| Change | Details |
| :--- | :--- |
| **Display monitor selector** | Target Primary, Cursor monitor, Active window monitor, or Monitor 1–4 |
| **Refined Liquid Glass** | Real-time desktop refraction, RGB chromatic dispersion, Fresnel rim highlights, and drag-reactive press glow |
| **Symmetric macOS drop** | Smooth 1:1 GPU-composited drop and upward retract with no oval distortion |
| **Full long messages** | Automatically expands card height for multi-line messages (enabled by default) |
| **High-resolution 96px app icons** | Smart fallback for Win32, portable, and system-tray apps so real app icons display instead of tray numbers |
| **Native toast hover-flash fix** | Four-layer suppression prevents the hidden bottom-right Windows toast from flashing on cursor hover |
| **Screen recording toggle** | Optional *Allow screen recording & screenshots* setting (disabled by default) at the bottom of Settings |

## Features

- **Shapes:** *Floating pill* (rounded gap below the top edge) or *Attached notch* (flush with the top bezel with curved concave shoulders).
- **Animations:** *iOS Dynamic Island* (two-stage icon pill to full card morph) or *macOS drop* (single smooth drop and retract).
- **Themes & glass:** Auto, Dark, or Light mode; real-time Liquid Glass refraction, classic frosted blur, or solid tint fallback; optional Ambient glow (Beta) matching the notification icon's dominant color.
- **Full-screen & DND:** Optional compact single-line pill over full-screen apps and games, plus a separate toggle to show notifications during Do Not Disturb.
- **Custom sounds:** Windows default, Silent, or your own `.mp3`, `.wav`, `.m4a`, `.aac`, `.wma`, `.flac`, or `.ogg` while cleanly muting the native toast sound.
- **Edge-to-edge typography:** No close button clutter, giving titles and messages full width.

## Good to Know

- While **Liquid Glass effect** is enabled and **Allow screen recording & screenshots** is **OFF** (default), the island uses `WDA_EXCLUDEFROMCAPTURE` so it can refract the live desktop behind itself every frame without capturing itself.
- Enabling **Allow screen recording & screenshots** allows OBS, Game Bar, and screenshots to capture the Liquid Glass notification using a frozen 1:1 pre-show desktop snapshot aligned to the card origin (no self-refraction feedback).
- Notifications are read from the local Windows notification database (`wpndatabase.db`) in read-only mode.
- **Notification-only island:** Nothing remains on screen when idle; the island appears only when a notification arrives and retracts afterward.

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Search for **Notify Enhanced** in the Windhawk catalog (or visit [windhawk.net/mods/notify-enhanced](https://windhawk.net/mods/notify-enhanced)), or import [`notify-enhanced.wh.cpp`](notify-enhanced.wh.cpp).
3. Click **Install** / **Compile Mod** and enable it.

## Credits & License

Licensed under **GPL-3.0**.
- The localized banner title list comes from **Notifications placement** by `m417z` (GPL-3.0).
- `QuietHoursActive`, `BannerAllowed`, `IsAppAudioAllowed`, `IsShellProcessWait`, and the `CreateFileW` banner-sound muting hook are adapted from **Compact Notifications** by `Wheatlay` (GPL-3.0).
