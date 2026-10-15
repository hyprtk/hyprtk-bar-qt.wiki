# Installer Internals

`install.sh` installs hyprtk-bar-qt into the Quickshell config dir and wires
Hyprland autostart. This page is the map of what it does; for the user-facing
flags see **[Installation](Installation)**.

---

## Flags

| Flag | Effect |
| --- | --- |
| `-h`, `--help` | Usage |
| `-u`, `--uninstall` | Remove everything installed |
| `--dry-run` | Check requirements, print the plan; change nothing |
| `--no-deps` | Skip system packages (implies `--no-extras`) |
| `--no-extras` | Skip optional feature binaries |
| `--wal-only` | Provision only the bundled pywal16 `wal` (implies `--no-deps` + `--no-extras`) |

---

## Flow

1. **Uninstall** (`--uninstall`) — removes the Quickshell config dir, install dir
   and cache; the `wal` + launcher symlinks; every `bin/*` helper; the desktop
   entry (`update-desktop-database`); the Nerd Font (`fc-cache`); strips its own
   autostart block from `autostart.lua`/`hyprland.lua`; removes `/usr/local/bin`
   symlinks.
2. **Detect the package manager** — probes `pacman`, `apt-get`, `dnf`, `zypper`,
   `xbps-install`, `apk`, `emerge`, `nix`, else `none`.
3. **Dry run** — prints the PM, the `qs`/`quickshell` path, `python3`, venv
   availability, whether `~/.local/bin` is on `PATH`, `WAYLAND_DISPLAY`,
   `HYPRLAND_INSTANCE_SIGNATURE`, whether the bundled pywal16 is present, the
   `DEPS` string, and whether deps are satisfied.
4. **System deps** — installs `${DEPS[$PM]}`; `emerge`/`nix` print a manual
   command instead of auto-installing. AUR extras use `yay`/`paru`; yay is
   bootstrapped from the AUR at a pinned commit if absent.
5. **Optional extras** — installs `${EXTRAS[$PM]}` unless `--no-extras`
   (or `--no-deps`).
6. **`--wal-only`** — provisions just `wal` and exits.
7. **Full install** — the steps below.

---

## Full install steps

- **Directories** — `mkdir` the install, Quickshell, bin, applications, config and
  cache dirs.
- **Nerd Font** — copies `assets/fonts/SymbolsNerdFont-Regular.ttf` to
  `~/.local/share/fonts/` (no-clobber) and runs `fc-cache`.
- **Bar themes / widget-themes** — copies `themes/` → `~/.config/hyprtk-bar-qt/themes/`
  and `assets/widgets/` → `~/.config/hyprtk-bar-qt/widget-themes/`.
- **Wallpapers** — copies `Wallpapers/` → `~/Pictures/Wallpapers/` (no-clobber).
- **Config backup** — an existing `config.json` is copied to `config.json.bak`.
- **QML shell tree** — copies `shell.qml` and **stages + swaps** each runtime
  subtree (`bar`, `surface`, `components`, `config`, `data`, `state`, `theme`,
  `backend`, `bin`) so removed modules don't linger; warns if the bar is already
  running; prunes `__pycache__`.
- **Scripts** — copies `scripts/` to `~/.local/share/hyprtk-bar-qt/scripts/` and
  makes them executable.
- **Config seeding + migration** — copies the repo `config.json` if none exists,
  then runs `paths.py` from both the install dir and the Quickshell dir to trigger
  the one-time legacy-config migration.
- **Bundled pywal16 + venv** — copies `vendor/pywal16` into the install dir; makes
  a `--system-site-packages` venv if absent; writes the `wal` launcher (which sets
  `PYTHONPATH` and runs `python -m pywal`).
- **Launcher + helpers** — symlinks every `bin/*` into `~/.local/bin`.
- **Desktop entry** — rewrites the `Exec=` line and installs the `.desktop` file.
- **Autostart** — strips any prior block and adds one that starts the wallpaper
  daemon then `hyprtk-bar-qt` on `hyprland.start`.
- **Config restore** — restores `config.json.bak` if the live config went missing.
- **Self-test** — verifies deps and runs `wal -v`.
- **Launcher reachability** — if `~/.local/bin` isn't on `PATH`, symlinks the
  launcher, the helpers and `wal` into `/usr/local/bin` when possible, else prints
  a `PATH` note.

---

## Requirements check

`deps_ok` requires `qs` (or `quickshell`), `python3` and the `venv` module. The
`DEPS` array includes the distro's Python/venv/pip packages; `EXTRAS` covers the
optional feature binaries (see **[Portability](Portability)**).

---

## Layout after install

```
~/.config/quickshell/hyprtk-bar-qt/   QML shell + backend + bin/
~/.config/hyprtk-bar-qt/config.json   your config
~/.config/hyprtk-bar-qt/themes/       bar themes
~/.config/hyprtk-bar-qt/widget-themes/
~/.local/share/hyprtk-bar-qt/         venv, vendor/pywal16, scripts/
~/.local/bin/hyprtk-bar-qt*           launcher + helpers (+ wal)
~/.cache/hyprtk-bar-qt/               thumbs, weather cache, cava conf
```

---

## See also

- **[Installation](Installation)** — the user-facing flow
- **[Bundling](Bundling)** — the vendored pywal16 and assets
- **[Development](Development)** — running from source
