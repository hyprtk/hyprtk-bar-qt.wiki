# Troubleshooting

Common problems and fixes. When in doubt, restart the bar with
`hyprtk-bar-qt` (or reload from the bar's right-click menu → **Reload**), and
check the terminal output for QML errors.

---

## The bar doesn't start

- **Missing Quickshell.** Check `command -v qs`. Where your distro doesn't
  package `quickshell`, build it from source and rerun `install.sh --no-deps`.
- **Qt6 QML modules missing.** Quickshell needs QtQuick, QtQuick.Layouts,
  QtQuick.Controls.Basic and Qt6 SVG. See **[Portability](Portability)**.
- **Run it in the foreground** to see errors: `qs -p ~/.config/quickshell/hyprtk-bar-qt`.

## The bar starts but is empty / a module is missing

A module shows only if its id is in `layout.left/center/right` **and** its
`enabled` flag is true. Add it on **Settings → Modules**, or in the config's
`layout` block. An unknown layout id renders nothing. See **[Modules](Modules)**.

## My settings changes do nothing

You may be editing the wrong config. hyprtk-bar-qt uses
`~/.config/hyprtk-bar-qt/config.json`; the retired GTK bar used
`~/.config/hyprtk-bar/config.json`. The Qt bar reads the GTK one **once**, on
first run, only to seed its own. Edit the Qt file (or use the panels).

## Notifications don't appear

- Another daemon may hold the bus name. hyprtk-bar-qt kills
  dunst/mako/swaync/xfce4-notifyd before registering — if one keeps respawning,
  stop it.
- The daemon may be disabled: check `HYPRTK_BAR_QT_NOTIFICATIONS` and
  `notifications.enabled`.
- Only one process can own `org.freedesktop.Notifications`.

See **[Notifications](Notifications)**.

## Tray icons look wrong

The tray draws a **Nerd Font glyph** chosen by heuristics, not the app's pixmap.
If an icon looks generic, the app's `id`/`icon`/`title` didn't match a known
keyword. Nerd Font must be installed (`SymbolsNerdFont-Regular.ttf`).

## A desktop widget is under the bar / hangs off the edge

Widgets are clamped to an inset of `barHeight + 3` px from every screen edge. If
one sits wrong, drag it (
**[Desktop Widgets](Desktop-Widgets)**) or nudge `margin_x`/`margin_y` in the
`widgets` block. Increase `height` if the bar overlaps the widget.

## I can't drag desktop widgets

Add the move binds (they are **not** set automatically):

```
bind  = SUPER SHIFT, mouse:272, exec, hyprtk-bar-qt-widget-move start
bindr = SUPER SHIFT, mouse:272, exec, hyprtk-bar-qt-widget-move stop
```

A `keyboard_mode=none` surface never sees the modifier, so the drag must be
driven from the compositor via the FIFO.

## Quick-settings sliders/toggles are inert

The relevant binary is missing: `wpctl` (volume/mic), `brightnessctl`
(brightness), `nmcli` (Wi-Fi), `bluetoothctl` (Bluetooth). Install the EXTRAS —
see **[Portability](Portability)**.

## System Monitor shows "unavailable" for the GPU (or no DIMMs)

GPU and DIMM detail need `lspci`/`rocminfo` (GPU) and `dmidecode` (DIMMs), which
may require privileges. Without them those panels show an "unavailable"
fallback.

## The visualizer shows no bars

`cava` isn't installed or failed to start — the widget falls back to a synthetic
animation. Install `cava` to visualize real audio.

## The weather widget is stuck or wrong

Weather uses the keyless Open-Meteo API and caches the last good result to
`~/.cache/hyprtk-bar-qt/weather.json`. Check the `city` and `units` in the
widget's block; a wrong city returns no data. Offline, it keeps showing the last
cached reading.

## The theme changed but rofi / the lock screen didn't

- **rofi** — `ThemeSync` re-links `~/.config/rofi/variant.rasi` on apply; if it
  drifts, re-apply from the Theme Manager (or run `sync-rofi-theme.sh`).
- **Lock screen** — `LockSync` re-tints the locker when `~/.cache/wal/colors.json`
  changes. For hyprlock the colours render into its own file; for the swaylock
  fallback the colours are rewritten in place. Re-apply from the Themer's Lock
  Screen page ("Re-apply Pywal Theme").

See **[Theming](Theming)**.

## A keybind helper does nothing

The `bin/` toggle helpers locate the **running** instance with `pgrep -a qs`. If
no bar is running, or `qs` is not the process name, they no-op. Launch the bar
first; then test e.g. `hyprtk-bar-qt-menu-toggle`.

## Only one monitor shows a bar

The `monitors` key controls this: `"primary"` shows one, `"all"` shows every
monitor, or list connectors (`["eDP-1","DP-1"]`). Edit it in the config's top
level.

## Reset the config

Stop the bar and remove (or rename) `~/.config/hyprtk-bar-qt/config.json`, then
restart — the installer's copy seeds a fresh default. Back it up first if you
want to keep your layout.

---

## See also

- **[Installation](Installation)** — requirements, flags, autostart
- **[Configuration](Configuration)** — the config reference
- **[Development](Development)** — running from source and the test suite
