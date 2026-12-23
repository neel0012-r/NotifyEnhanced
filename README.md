# Notify Enhanced

[![Windhawk Catalog](https://img.shields.io/badge/Windhawk-notify--enhanced-58a6ff?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)](https://windhawk.net/mods/notify-enhanced)
[![Version](https://img.shields.io/badge/Version-1.2.0-a78bfa?style=flat-square&labelColor=0d1117)](notify-enhanced.wh.cpp)
[![License](https://img.shields.io/badge/License-GPL--3.0-34d399?style=flat-square&labelColor=0d1117)](https://www.gnu.org/licenses/gpl-3.0.html)

Notify Enhanced replaces the default Windows 11 toast banner with a compact, Dynamic Island-style notification island at the top center of your screen. It stays hidden while idle, morphs in smoothly when a notification arrives, and retracts cleanly when done. Notification Center (`Win+N`) keeps working as usual.

> **Tip:** Right-click anywhere on a notification to dismiss it immediately.

## Previews

![Liquid Glass - Expanded multi-line message](previews/liquid-glass-multiline.webp)  
**Liquid Glass — Expanded multi-line message**

![Liquid Glass - Compact single-line pill](previews/liquid-glass-compact.webp)  
**Liquid Glass — Compact single-line pill**

![Floating pill - iOS Dynamic Island](previews/floating-pill-ios.webp)  
**Floating pill — iOS Dynamic Island**

![Floating pill - macOS drop](previews/floating-pill-macos.webp)  
**Floating pill — macOS drop**

![Attached notch - iOS Dynamic Island](previews/attached-notch-ios.webp)  
**Attached notch — iOS Dynamic Island**

![Attached notch - macOS drop](previews/attached-notch-macos.webp)  
**Attached notch — macOS drop**

## What's New in v1.2.0

- **Auto-expanding multi-line messages:** Dynamically expands card height to display full long messages (e.g. WhatsApp, Telegram) instead of truncating to a single line.
- **Multi-monitor selection:** Choose **Primary monitor**, **Monitor with mouse cursor**, **Monitor with active window**, or a specific display (**Monitor 1–4**).
- **Screen recording & screenshot support:** New *Allow screen recording & screenshots* toggle lets Liquid Glass notifications appear in OBS, Game Bar, and screenshots while refracting a clean desktop snapshot behind them.
- **Upgraded app icon resolution:** Multi-stage lookup pipeline covering Windows `HandlerAssets`, `AppsFolder`, Registry AUMID, `.exe` / KnownFolder GUID paths, and running process executables for portable and tray apps.
- **Zero-flash banner suppression:** Ghost-style native toast suppression (`WS_EX_TRANSPARENT` + alpha `0` + off-screen X/Y) eliminates 1-frame native toast flashes and stray hover hit-testing.
- **Refined animations:** Symmetric **macOS drop** enter/retract curves with clean reverse mirroring.

## Features

**Shape**
- **Floating pill** sits slightly below the top edge with fully rounded corners.
- **Attached notch** sits flush with the top bezel and blends in with curved shoulders.

**Animation**
- **iOS Dynamic Island** drops in as a compact icon pill, expands into the full card, then collapses back before tucking away.
- **macOS drop** uses a smooth, symmetric drop and retract with no intermediate pill stage.

**Appearance**
- **Liquid Glass effect:** Real-time optical refraction of the live desktop behind the island with subtle chromatic edge dispersion, Fresnel specular highlights, fluid spring physics, and tactile click feedback *(requires Frosted glass backdrop and Windows transparency effects)*.
- Follows Windows light or dark mode automatically, or can be forced to either theme.
- Classic frosted glass backdrop, with a solid tint fallback when Windows transparency effects are turned off.
- Adjustable size, corner radius, shoulder curve, top gap, tint, and accent colors.
- Ambient glow (Beta) tints the notch with the dominant color of the notification icon.

**Interaction**
- **Left-click** opens the app or link behind the notification (or only dismisses it, depending on your setting).
- **Right-click anywhere on the notification** immediately dismisses it.
- Auto-hide pauses while your cursor hovers over the notification.
- Multi-monitor routing (Primary, Cursor, Active window, or Monitor 1–4).
- Optional compact single-line pill over full-screen apps and games, plus a toggle to show notifications during Do Not Disturb.

**Sound**
- Keep the Windows default sound, mute notifications, or pick your own audio file (`.mp3`, `.wav`, `.m4a`, `.aac`, `.wma`, `.flac`, `.ogg`) with adjustable playback volume.

## Good to know

- The native Windows toast banner is hidden by default across `explorer.exe` and `ShellExperienceHost.exe`. Turn off *Hide Windows toast banner* if you want to see both.
- While *Liquid Glass effect* is enabled and *Allow screen recording & screenshots* is off (default), the island uses `WDA_EXCLUDEFROMCAPTURE` so it can continuously refract the live desktop behind itself without capturing itself. Enable *Allow screen recording & screenshots* to make it visible in screen recorders and screenshots.
- While the sound is set to *Custom file* or *Silent*, the native Windows banner sound is muted cleanly without altering your Windows settings.
- Notifications are read from the local Windows notification database in read-only mode and follow Windows Do Not Disturb and per-app banner settings (unless *Show during Do Not Disturb* is enabled).

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Search for **Notify Enhanced** in the Windhawk catalog (or visit [windhawk.net/mods/notify-enhanced](https://windhawk.net/mods/notify-enhanced)), or import [`notify-enhanced.wh.cpp`](notify-enhanced.wh.cpp).
3. Click **Install** / **Compile Mod** and enable it.

## Credits & License

Licensed under **GPL-3.0**.
- The localized banner title list comes from **Notifications placement** by `m417z` (GPL-3.0).
- `QuietHoursActive`, `BannerAllowed`, `IsAppAudioAllowed`, `IsShellProcessWait`, and the `CreateFileW` banner-sound muting hook are adapted from **Compact Notifications** by `Wheatlay` (GPL-3.0).
