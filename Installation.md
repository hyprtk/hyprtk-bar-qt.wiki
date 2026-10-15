# Installation

hyprtk-bar-qt ships a single `install.sh` that detects your package manager,
installs the required packages, copies the QML shell into the Quickshell config
dir, provisions the bundled pywal16, and wires Hyprland autostart. This page
covers requirements, the install flags, what lands where, running, autostart and
uninstall. For the script's internals see **[Installer Internals](Installer-Internals)**.

---

## Requirements

The hard requirement is **Quickshell** (`quickshell` / `qs`) plus the **Qt6 QML
modules** (QtQuick, QtQuick.Layouts, QtQuick.Controls.Basic, SVG). `install.sh`
installs these via its per-family `DEPS` array; Quickshell is the common blocker —
where a distro does not package it, build it from source and rerun with
`--no-deps`. See **[Portability](Portability)** for the full per-family table.

Also needed:

- A **Hyprland** session
- **Python ≥ 3.10** with the `venv` module (only to run the bundled `wal`)
- Optional feature binaries (NetworkManager, bluez, pipewire, brightnessctl,
  `cliphist`, `cava`, ImageMagick/Pillow, …) — each feature degrades gracefully
  if missing; installed via the `EXTRAS` array

---

## Quick install

```bash
git clone https://github.com/hyprtk/hyprtk-bar-qt.git
cd hyprtk-bar-qt
./install.sh
```

Re-running `install.sh` is safe: the runtime subtree is staged and swapped so
removed modules do not linger, and an existing `config.json` is backed up
(`config.json.bak`) and left in place.

---

## Flags

| Flag | Effect |
| --- | --- |
| `-h`, `--help` | Usage |
| `-u`, `--uninstall` | Remove everything installed |
| `--dry-run` | Check requirements and print the plan; change nothing |
| `--no-deps` | Skip system package installation (implies `--no-extras`) |
| `--no-extras` | Skip the optional feature binaries |
| `--wal-only` | Provision **only** the bundled pywal16 `wal`; implies `--no-deps` + `--no-extras` and never touches the package manager or root |

Unknown options are warned about and ignored.

---

## What gets installed where

| Artifact | Location |
| --- | --- |
| QML shell, backend and `bin/` | `~/.config/quickshell/hyprtk-bar-qt/` |
| Vendored pywal16 + venv | `~/.local/share/hyprtk-bar-qt/{vendor/pywal16,venv}` |
| Runtime scripts | `~/.local/share/hyprtk-bar-qt/scripts/` |
| Launcher + helpers (+ `wal`) | `~/.local/bin/` |
| Desktop entry | `~/.local/share/applications/hyprtk-bar-qt.desktop` |
| Config | `~/.config/hyprtk-bar-qt/config.json` |
| Bar themes / widget-themes | `~/.config/hyprtk-bar-qt/{themes,widget-themes}/` |
| Nerd Font | `~/.local/share/fonts/SymbolsNerdFont-Regular.ttf` |
| Wallpapers | `~/Pictures/Wallpapers/` (no-clobber) |
| Cache | `~/.cache/hyprtk-bar-qt/` |

---

## Run

From the installed launcher:

```sh
hyprtk-bar-qt          # launcher on ~/.local/bin
# or: qs -c hyprtk-bar-qt
```

From source (without installing):

```sh
./bin/hyprtk-bar-qt          # resolves symlinks, runs the config migration, then `qs -p <root>`
qs -p /path/to/hyprtk-bar-qt # explicitly
```

---

## Autostart

`install.sh` adds a block to `~/.config/hypr/autostart.lua` (or `hyprland.lua`)
that starts the wallpaper daemon (`awww-daemon`/`swww-daemon`, whichever exists)
and then launches `~/.local/bin/hyprtk-bar-qt` on `hyprland.start`. Re-running the
installer strips and rewrites its own block. If neither Hyprland config file
exists, the installer prints the block to add manually.

Disable the built-in notification daemon (see **[Notifications](Notifications)**)
by launching with `HYPRTK_BAR_QT_NOTIFICATIONS=0`.

---

## Keybind helpers

`install.sh` links these helpers into `~/.local/bin` (each resolves the **running**
instance with `pgrep -a qs`, so a dev checkout works too):

| Helper | Action |
| --- | --- |
| `hyprtk-bar-qt-menu-toggle` | Toggle the start menu |
| `hyprtk-bar-qt-arc-toggle` | Toggle the arc menu |
| `hyprtk-bar-qt-clipboard-toggle` | Toggle the clipboard history |
| `hyprtk-bar-qt-settings-toggle` | Toggle the settings panel |
| `hyprtk-bar-qt-themer-toggle` | Toggle the Theme Manager |
| `hyprtk-bar-qt-widget-move` | Start/stop desktop-widget move mode |

Example Hyprland binds:

```
bind  = SUPER, Space, exec, hyprtk-bar-qt-menu-toggle
bind  = SUPER CTRL, M, exec, hyprtk-bar-qt-arc-toggle
bind  = SUPER CTRL, C, exec, hyprtk-bar-qt-clipboard-toggle
bind  = SUPER SHIFT, mouse:272, exec, hyprtk-bar-qt-widget-move start
bindr = SUPER SHIFT, mouse:272, exec, hyprtk-bar-qt-widget-move stop
```

---

## Uninstall

```sh
./install.sh --uninstall
```

Removes the Quickshell config dir, the install dir, the cache, the `wal` and
launcher symlinks, every helper, the desktop entry and Nerd Font, and strips the
autostart block. It also removes the `/usr/local/bin` symlinks if present. Your
`~/.config/hyprtk-bar-qt/config.json` (and themes) are under the config dir; back
them up first if you want to keep them.
