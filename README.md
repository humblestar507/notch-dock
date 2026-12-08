# Notch Dock for Windows (Windhawk Mod)

A fluid, pure-black replacement for the Windows taskbar and system tray, built as a native C++ [Windhawk](https://windhawk.net/) mod for `explorer.exe`.

Inspired by the Camera Control overlay on iPhone and macOS's notch aesthetic, **Notch Dock** splits the taskbar into two minimal, spring-animated surfaces that grow organically out of your screen edges with soft Bezier shoulders:

1. **Bottom Notch Dock** — pinned & running apps, live DWM window thumbnails that seamlessly melt into the dock contour, and a fast built-in app launcher (`Start` button & `Win` key).
2. **Top Control Notch** — hover the top-center edge to peek at the time; click to expand media playback (SMTC + album art), volume slider, Wi-Fi, Bluetooth, notifications, quick settings, and live system tray icons.

![Bottom Notch Dock with Live Window Preview](images/dock.png)

![Top Control Notch](images/top-notch.png)

## Features

- **Critically-Damped Spring Physics:** Frame-rate-independent animations (60 Hz to 165+ Hz) with zero bounce or jitter.
- **Smart Auto-Hide:** Stay visible on an open desktop and automatically tuck away only when the active window overlaps the dock (plus full auto-hide, always-visible, and fullscreen/game suppression).
- **Merged Live Window Previews:** Hovering a running app grows a live DWM thumbnail tab out of the dock using smooth signed-distance-field (`SDF`) filleting — even when hanging past the left or right edge of the dock.
- **Instant Built-in Start Launcher:** 5-column grid with multi-threaded background icon preloading, instant search, full keyboard navigation (`Arrows`, `Tab`, `Enter`, `Esc`, `Ctrl+Backspace`, `Ctrl+V`), interactive overlay scrollbar, soft edge fades, and quick Restart / Shut down buttons (can be toggled off in settings to use the native Windows Start menu).
- **Top Control Island:** Media controls, scroll-wheel volume adjustment, battery indicator, Wi-Fi/Bluetooth/Notification shortcuts, and an expandable live system tray strip.
- **Zero External Dependencies:** Single-file C++20 Windhawk mod (`notch-dock.wh.cpp`), DPI-aware across any resolution and scaling factor.

## Installation (via Windhawk)

1. Install [Windhawk](https://windhawk.net/).
2. Open Windhawk and search for **Notch Dock** in the Mods catalog *(or click **Create a new mod** in the bottom-right corner, paste the contents of [`notch-dock.wh.cpp`](notch-dock.wh.cpp), and click **Compile Mod**)*.
3. Customize behavior anytime under the mod's **Settings** tab.

## Controls

| Input | Action |
|---|---|
| **Left click on app** | Launch, activate, cycle windows, or minimize |
| **Drag app icon** | Reorder icons on the dock |
| **Middle click** | Open new window (or close hovered window preview) |
| **Right click on app** | New window, Pin / Unpin, Close window(s) |
| **Left click Start / `Win` key** | Open built-in Start launcher (or native Start menu) |
| **Right click Start / top notch** | Quick menu: Task Manager, File Explorer, Settings, toggle native taskbar |
| **Hover top-center edge** | Show clock pill (click to open full control panel) |
| **Scroll over top notch** | Adjust system volume |

## License

[MIT](LICENSE) © alyx
