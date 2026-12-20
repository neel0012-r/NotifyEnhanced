# Notify Enhanced

[![Windhawk Catalog](https://img.shields.io/badge/Windhawk-notify--enhanced-58a6ff?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)](https://windhawk.net/mods/notify-enhanced)
[![Version](https://img.shields.io/badge/Version-1.1.0-a78bfa?style=flat-square&labelColor=0d1117)](notify-enhanced.wh.cpp)
[![License](https://img.shields.io/badge/License-GPL--3.0-34d399?style=flat-square&labelColor=0d1117)](https://www.gnu.org/licenses/gpl-3.0.html)

Notify Enhanced replaces the default Windows 11 toast banner with a compact notification island at the top center of your screen. It stays hidden while idle, animates in when a notification arrives, and retracts when it is done. Notification Center (`Win+N`) keeps working as usual.

## Previews

![Floating pill - iOS Dynamic Island](previews/floating-pill-ios.webp)  
**Floating pill — iOS Dynamic Island**

![Floating pill - macOS drop](previews/floating-pill-macos.webp)  
**Floating pill — macOS drop**

![Attached notch - iOS Dynamic Island](previews/attached-notch-ios.webp)  
**Attached notch — iOS Dynamic Island**

![Attached notch - macOS drop](previews/attached-notch-macos.webp)  
**Attached notch — macOS drop**

## Features

**Shape**
- **Floating pill** sits slightly below the top edge with fully rounded corners.
- **Attached notch** sits flush with the top edge of the screen and blends in with curved shoulders.

**Animation**
- **iOS Dynamic Island** drops in as a small icon pill, expands into the full card, then collapses back into the pill before tucking away.
- **macOS drop** is a single smooth drop and retract, with no intermediate stage.

**Appearance**
- **Liquid Glass effect (v1.1.0):** Real-time optical refraction of the live desktop behind the island with subtle chromatic edge dispersion, Fresnel specular highlights, fluid bounce physics, and tactile click feedback *(requires Frosted glass and Windows transparency effects)*.
- Follows the Windows light or dark mode automatically, or can be forced to either theme.
- Classic frosted glass backdrop, with a solid tint fallback when Windows transparency effects are turned off.
- Adjustable size, corner radius, shoulder curve, position and colors.
- Ambient glow (Beta) tints the notch with the dominant color of the notification icon.

**Interaction**
- Left-click opens the app or link behind the notification, or only dismisses it.
- Right-click, or the close button shown on hover, always dismisses.
- Auto-hide pauses while the cursor is over the notification.
- Optionally shows on whichever monitor currently has the cursor.
- Optional compact single-line pill when full-screen apps or games are active, plus an option to show notifications during Do Not Disturb.

**Sound**
- Keep the Windows default sound, mute notifications, or pick your own audio file (`.mp3`, `.wav`, `.m4a`, `.aac`, `.wma`, `.flac`, `.ogg`) using the built-in File Explorer browse button.

## Good to know

- The native Windows toast banner is hidden by default across `explorer.exe` and `ShellExperienceHost.exe` (DWM cloaking + cross-process state sync). Turn off *Hide Windows toast banner* if you want to see both.
- While *Liquid Glass effect* is enabled, the island uses `WDA_EXCLUDEFROMCAPTURE` so it can refract the live desktop behind itself without capturing itself. Because of this, it does not appear in screenshots, screen recordings, or screen sharing while Liquid Glass is active.
- While the sound is set to *Custom file* or *Silent*, the native Windows banner sound is muted cleanly without altering your Windows settings.

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Search for **Notify Enhanced** in the Windhawk catalog (or visit [windhawk.net/mods/notify-enhanced](https://windhawk.net/mods/notify-enhanced)), or import [`notify-enhanced.wh.cpp`](notify-enhanced.wh.cpp).
3. Click **Install** / **Compile Mod** and enable it.

## Credits & License

Licensed under **GPL-3.0**.
- The localized banner title list comes from **Notifications placement** by `m417z` (GPL-3.0).
- `QuietHoursActive`, `BannerAllowed`, `IsAppAudioAllowed`, `IsShellProcessWait`, and the `CreateFileW` banner-sound muting hook are adapted from **Compact Notifications** by `Wheatlay` (GPL-3.0).
