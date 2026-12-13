# Notify Enhanced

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
- Follows the Windows light or dark mode automatically, or can be forced to either theme.
- Frosted glass backdrop, with a solid tint fallback when Windows transparency effects are turned off.
- Adjustable size, corner radius, shoulder curve, position and colors.
- Ambient glow (Beta) tints the notch with the dominant color of the notification icon.

**Interaction**
- Left-click opens the app or link behind the notification, or only dismisses it.
- Right-click, or the close button shown on hover, always dismisses.
- Auto-hide pauses while the cursor is over the notification.
- Optionally shows on whichever monitor currently has the cursor.

**Sound**
- Keep the Windows default sound, mute notifications, or play your own file (`.mp3`, `.wav`, `.m4a`, `.aac`, `.wma`, `.flac`, `.ogg`).

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. Create a new mod or import [`notify-enhanced.wh.cpp`](notify-enhanced.wh.cpp).
3. Click **Compile Mod** and enable it.
