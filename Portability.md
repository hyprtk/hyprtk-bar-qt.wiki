# Portability

hyprtk-bar-qt is a **Quickshell (Qt6)** app with a **stdlib-only Python** backend.
The hard requirement is **Quickshell** (`qs`) plus the Qt6 QML modules
(`QtQuick`, `QtQuick.Layouts`, `QtQuick.Controls.Basic`, SVG). `install.sh`
installs the per-family packages below via its `DEPS` array (`--no-deps` skips it).

> Quickshell is the common blocker — where a family does not package it, build it
> from source and rerun with `--no-deps`.

---

## Required (the bar cannot run without it)

| Family | Packages |
| --- | --- |
| pacman | `quickshell qt6-base qt6-declarative qt6-svg` |
| apt | `quickshell qt6-base-dev qt6-declarative-dev libqt6svg6-dev` |
| dnf | `quickshell qt6-qtbase qt6-qtdeclarative qt6-qtsvg` |
| zypper | `quickshell libQt6Core6 libQt6Gui6 libQt6Qml6 libQt6Quick6 libQt6Svg6` |
| xbps | `quickshell qt6-base qt6-declarative qt6-svg` |
| apk | `quickshell qt6-qtbase qt6-qtdeclarative qt6-qtsvg` |
| emerge | `gui-apps/quickshell dev-qt/qtbase dev-qt/qtdeclarative dev-qt/qtsvg` |
| nix | `quickshell qt6.qtbase qt6.qtdeclarative qt6.qtsvg` |

Python 3.10+ and the `venv` module are needed — the venv only runs the bundled
`wal`. Quickshell's optional service modules (SystemTray, Notifications, Mpris,
Hyprland) ship with the Quickshell package.

> `install.sh`'s `DEPS` array additionally lists the distro's `python`
> / `python3-venv` / `python3-pip` packages; the table above is the QML/Qt core
> only. For the exact full strings see **[Installer Internals](Installer-Internals)**.

---

## Optional feature binaries (degrade gracefully)

Installed via the `EXTRAS` array (`--no-extras` skips them). None is required —
each feature simply disappears when its binary is missing:

| Feature | Binary / package |
| --- | --- |
| Wi-Fi | NetworkManager / `nmcli` |
| Bluetooth | bluez / `bluetoothctl` |
| Volume / mic | pipewire / `wpctl` |
| Brightness | `brightnessctl` (with a `hyprsunset` gamma fallback) |
| System monitor (DIMMs, GPU, drives) | `dmidecode`, `pciutils` (`lspci`), `rocminfo` |
| Clipboard | `cliphist` + `wl-clipboard` |
| Folder picker | the bar's own QML folder picker (no external tool) |
| Wallpaper / theme | `awww` / `swww`, `matugen` |
| Audio visualizer | `cava` |
| Thumbnails | ImageMagick, Pillow |
| Icon colourisation | `papirus-icon-theme` + `papirus-folders` (AUR on Arch) |
| Privileged actions | polkit / `pkexec` |

---

## Feature availability

| Capability | Needs | Missing → |
| --- | --- | --- |
| Bar, all modules, theming | Quickshell + Qt6 | bar does not start |
| Workspaces / tasklist / window | Hyprland session | modules render empty |
| Quick settings (Wi-Fi/BT/vol/bright) | `nmcli`, `bluetoothctl`, `wpctl`, `brightnessctl` | that slider/toggle is inert |
| System monitor dialog | `dmidecode`/`lspci`/`rocminfo` for the richer pages | pages fall back / show "unavailable" |
| Clipboard history | `cliphist` + `wl-clipboard` | history empty |
| Visualizer | `cava` | synthetic sine fallback |
| Wallpaper thumbnails | PIL, ImageMagick or `vipsthumbnail` | falls back / no thumbs |
| Notifications | none extra (built in) | — |

---

## Notes

- The bar is **Wayland/Hyprland-oriented**; layer-shell placement is provided by
  Quickshell itself (no separate `gtk4-layer-shell`).
- `qs` is invoked as `qs -p ~/.config/quickshell/hyprtk-bar-qt`.
- **Nix** users can use the shipped `flake.nix` / `derivation.nix`
  (`packages.hyprtk-bar-qt`).
