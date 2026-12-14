# Notch Dock for Windows

Notch Dock is a single-file C++ [Windhawk](https://windhawk.net/) mod for Windows Explorer. It puts running apps along the bottom edge and media and system controls at the top.

![Top panel with media playback and volume controls](images/top-notch.gif)

Hover at the top center to see the clock and current artwork. Click to open the panel. Controls fade into place and brighten on hover. Changing tracks or adjusting volume leaves the panel closed.

![Dock sliding into view, switching apps and hiding](images/dock.gif)

## Dock and Start

- Start stays at the left edge. Drag other apps to reorder them.
- Hover over a running app for a live DWM preview. Icons keep their size and position.
- Choose smart hide, auto-hide or always visible. Fullscreen suppression is available in settings.
- Windows Start is the default. Turn on **Use the dock launcher instead of Windows Start** for pinned shortcuts, a full-width application list and keyboard search.

![Optional launcher with pinned shortcuts and app list](images/launcher.gif)

These animations use the mod's renderer with sample apps, media and simulated input.

## Install

1. Install [Windhawk](https://windhawk.net/).
2. Download the [latest release](https://github.com/humblestar507/notch-dock/releases/latest) or open the [source](notch-dock.wh.cpp).
3. In Windhawk, choose **Create a new mod**, replace the template with the full source and select **Compile Mod**.

The [Windhawk submission](https://github.com/ramensoftware/windhawk-mods/pull/8454) is separate. Its external catalog listing can contain an earlier revision.

**Taskbar behavior** - Hiding the native taskbar enables Windows auto-hide. The mod saves the previous setting per user and restores it when unloaded.

**Activity HUD** - Optional cards show AC connection, Bluetooth audio connections and legacy tray balloons. Battery percentages depend on device support. The download line covers current-user BITS downloads with a known size. Windows may show its own system volume indicator.

## Controls

| Input | Action |
|---|---|
| **Left click on app** | Launch, activate, cycle windows, or minimize |
| **Drag app icon** | Reorder icons on the dock |
| **Middle click** | Open new window (or close hovered window preview) |
| **Right click on app** | New window, Pin / Unpin, Close window(s) |
| **Left click Start / `Win` key** | Open Windows Start (or the dock launcher if enabled) |
| **Right click Start / top notch** | Quick menu: Task Manager, File Explorer, Settings, toggle native taskbar |
| **Hover top-center edge** | Show clock pill (click to open full control panel) |
| **Scroll over top notch** | Adjust system volume |

## License

[MIT](LICENSE) © alyx
