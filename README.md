# HyperDesktop Unlock

Turns an external USB-C monitor into a **separate desktop display** (not a mirror) on Xiaomi phones running **HyperOS 4 (Android 17)**, where Xiaomi ships Android's connected-display / desktop code but keeps it disabled.

## Features
- Brings back the hidden **Computer** (Desktop) button in the "Connect to external display" dialog
- The monitor gets its own status bar and mouse cursor; apps opened there stay there
- Neutralises Xiaomi's mirroring enforcer (`SecondaryDisplayPolicy`)
- Starts [SmartDock](https://github.com/axel358/smartdock) (or Taskbar) on the monitor and turns off the phone screen
- **Floating windows on the monitor** (experimental, off by default): move, snap to halves and quarters by dragging to the edges, free resize, click to bring to front, Win+Arrow keys to snap, maximize and minimize
- Optional **touchpad mode**: the phone controls the monitor's pointer (tap, two-finger scroll and right click, pinch to zoom, edge swipe for Back), with the on-screen keyboard on the phone
- Desktop keyboard shortcuts: Alt+Tab with preview bar, monitor screenshots, Win+Shift+Arrow to move apps between displays, Alt+F4, Win+D, Win+P…
- **Auto-dim**: darkens the monitor following the phone's light sensor, pauses during HDR
- **Status bar on the monitor works with the mouse**: notifications and control center open on the monitor
- Main switch to go back to stock without a reboot
- Quick Settings tiles (Computer ↔ Mirroring, Touchpad), monitor density/resolution/refresh settings, diagnostic report
- Update check in the settings app (banner with direct APK download, optional notification)

## Requirements
- Xiaomi phone with DisplayPort Alt Mode over USB-C (tested: Xiaomi 15, Xiaomi 14)
- HyperOS 4 / Android 17
- Scope: **System Framework**, **System UI**, **Settings**, then reboot

## Limits
Floating windows are experimental and tested only on a Xiaomi 15; turn them on in the module's *Monitor* section. Without them, apps run full screen on the monitor.

Full documentation, troubleshooting and source code: https://github.com/the-marox/HyperDesktopUnlock
