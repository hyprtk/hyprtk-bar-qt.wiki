# hyprtk-bar-qt

**A modern, feature-complete taskbar for the Hyprland Wayland compositor** — the
hyprtk taskbar rewritten on **Qt**: QML presentation on
[Quickshell](https://quickshell.org/) with a toolkit-free **Python** backend. It
hosts app launchers, workspaces, a task list, system monitoring, a system tray,
quick settings, a start menu, a Mission-Center-style system monitor, a built-in
notification daemon, free-floating desktop widgets — all themed live from your
**pywal16** palette.

> The Qt rewrite replaced the GTK4 `hyprtk-bar`. QtWidgets has no supported
> layer-shell binding for Python, so the shell is QML and any logic that is
> awkward in QML lives in a Qt-free Python backend.

---

## Highlights

| | |
| --- | --- |
| **Modular bar** | Arrange modules across left / centre / right from the settings panel — no config-file surgery |
| **Live theming** | One wallpaper drives the whole palette via pywal16; the bar, panels and widgets re-tint with zero restart |
| **Start menu** | Built in — search, categories, favourites, recents, 4 layouts (whisker / win7 / win11 / plasma), power bar |
| **Arc menu** | A corner FAB whose items fan out along an arc (Material style) |
| **Task list** | Pinned + running apps, click to focus/minimise, middle-click to close, right-click menu |
| **Notification centre** | Its own `org.freedesktop.Notifications` daemon — toasts + history, **no separate daemon** |
| **System tray** | Full StatusNotifier (SNI) support, native `com.canonical.dbusmenu` menus |
| **Quick settings** | Wi-Fi / Bluetooth / volume / mic / brightness flyout |
| **System monitor** | Mission-Center-style dialog with live CPU/RAM/disk/network/GPU graphs and an Apps page |
| **Desktop widgets** | Free-floating clock, resources, disks, network, weather, sysinfo and audio visualizer — drag to place, snap into groups, never overlay the bar |
| **Media** | MPRIS now-playing module with transport controls |
| **Multi-monitor** | One bar per monitor, each with its own module row |

---

## Install

```bash
git clone https://github.com/hyprtk/hyprtk-bar-qt.git
cd hyprtk-bar-qt
./install.sh
```

This detects your package manager, installs the required Quickshell/Qt6 packages,
copies the QML shell into `~/.config/quickshell/hyprtk-bar-qt/`, builds a
`--system-site-packages` virtualenv in `~/.local/share/hyprtk-bar-qt/`, vendors
pywal16 so `wal` works with no separate install, drops a `hyprtk-bar-qt` launcher
on `~/.local/bin`, and wires Hyprland autostart.

See **[Installation](Installation)** for flags, autostart and uninstall.

---

## Wiki contents

### Onboarding

| Page | For |
| --- | --- |
| **[Installation](Installation)** | Requirements → install → autostart → uninstall |
| **[Architecture](Architecture)** | How the bar is put together (principal-level overview) |
| **[Portability](Portability)** | The per-distro dependency model and feature matrix |

### Using it

| Page | Covers |
| --- | --- |
| **[Configuration](Configuration)** | `~/.config/hyprtk-bar-qt/config.json` reference |
| **[Modules](Modules)** | Every module id, its options and behaviour |
| **[Theming](Theming)** | pywal / imported / manual palettes and the Theme Manager |
| **[Menus](Menus)** | The start menu (4 layouts), the arc menu and the bar menu |
| **[Notifications](Notifications)** | The built-in notification daemon and centre |
| **[System Tray](System-Tray)** | StatusNotifier items and native DBusMenu |
| **[Panels](Panels)** | Quick settings, system monitor, clipboard, calendar, about |
| **[Desktop Widgets](Desktop-Widgets)** | Free-floating clock / resources / disk / network / weather / sysinfo / visualizer, snapping and placement |
| **[Settings Window](Settings-Window)** | The live settings panel, page by page |
| **[Troubleshooting](Troubleshooting)** | Common problems and fixes |

### Internals

| Page | Covers |
| --- | --- |
| **[Installer Internals](Installer-Internals)** | `install.sh` — deps, venv, self-test, autostart wiring |
| **[Bundling](Bundling)** | Vendored scripts and the bundled pywal16 |
| **[Development](Development)** | Project layout, running from source, the test suite |

---

## Companion wikis

hyprtk-bar-qt is part of the hyprtk desktop suite. The full desktop installer and
Hyprland configuration are documented in the companion wiki:

| Project | What it is | Docs |
| --- | --- | --- |
| **hyprtk dots** | The any-distro Hyprland installer + desktop config that installs and autostarts the bar | **[hyprtk dots wiki ↗](https://github.com/hyprtk/dotfiles/wiki)** |
| **hyprtk-usb** | Write a hyprtk ISO to a USB stick (+ persistence) | [repository ↗](https://github.com/hyprtk/hyprtk-usb) |
| **hyprtk-bar (GTK)** | The retired GTK4 bar this rewrite replaces | [repository ↗](https://github.com/hyprtk/hyprtk-bar) |

---

## Requirements

- A **Hyprland** session (the bar drives `hyprctl` + the Hyprland event socket)
- **Quickshell** (`quickshell` / `qs`) — Arch `extra`, Debian, NixOS; built from
  source where a distro does not package it
- **Qt 6** — QtQuick, QtQuick.Layouts, QtQuick.Controls.Basic, SVG (pulled in by
  Quickshell)
- **Python ≥ 3.10** (backend only; **stdlib only**, no third-party deps)

No **PySide6** is required: the shell runs inside Quickshell's own Qt.

---

## License

GPL-2.0 — see [LICENSE](https://github.com/hyprtk/hyprtk-bar-qt/blob/master/LICENSE).
