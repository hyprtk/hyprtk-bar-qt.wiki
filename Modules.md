# Modules

The bar is a row of **modules** arranged into three sections — **left**,
**centre**, **right** — from the `layout` block of
`~/.config/hyprtk-bar-qt/config.json` (`bar/Bar.qml:17-19`). Each section is an
independent `RowLayout`, so the centre is anchored to the true centre regardless
of the side widths (`bar/Bar.qml:78-108`). The **Settings → Modules** page moves
modules between sections and reorders them — no drag-and-drop.

This page lists every module id you can place in `layout.*`, what it renders and
the config it reads.

---

## Module reference

| id | QML | Renders | Config block |
| --- | --- | --- | --- |
| `start_button` | `bar/modules/StartButton.qml` | Start-menu button | `center` |
| `quicklinks` | `bar/modules/Quicklinks.qml` | Launcher glyph tiles | `quicklinks` |
| `workspaces` | `bar/modules/Workspaces.qml` | Workspace chips | `workspaces` |
| `tasklist` | `bar/modules/Tasklist.qml` | Pinned + running windows | `center.pinned` |
| `window` | `bar/modules/ActiveWindow.qml` | Active window title | `window` |
| `updates` | `bar/modules/Updates.qml` | Pending-update count | `updates` |
| `net` | `bar/modules/Net.qml` | RX/TX rates + sparklines | — |
| `tray` | `bar/modules/Tray.qml` | StatusNotifier items | `tray` |
| `kbstate` | `bar/modules/KbState.qml` | Caps / Num Lock | — |
| `notifications` | `bar/modules/NotificationsButton.qml` | Bell + unread badge | `notifications` |
| `clock` | `bar/modules/Clock.qml` | Time + calendar popup | `clock` |
| `media` | `bar/modules/Media.qml` | MPRIS transport + title | `media` |
| `sysmon` | `bar/modules/SysMonitor.qml` | CPU / RAM / disk % | `sysmon` |
| `themer` | `bar/modules/ThemerButton.qml` | Theme-Manager button | `themer` |
| `settings` | `bar/modules/SettingsButton.qml` | Settings button | — |
| `quicksettings` | `bar/modules/QuickSettingsButton.qml` | Quick-settings button | `quicksettings` |

An unknown id renders nothing (`bar/Bar.qml:59`).

---

## start_button — `start_button`

A themed icon button showing `center.start_glyph`. Left-click registers its screen
and toggles `UiState.startMenuOpen` (`bar/modules/StartButton.qml:17-20`). Gated
by `center.start_button`.

## quicklinks — `quicklinks`

A row of launcher glyph tiles from `quicklinks.links`. Left-click runs `command`
(or a special action: `wallpaper` → the Theme Manager, `cliphist` → the
clipboard); right-click runs `command_right` (or the entry's `alt`); middle-click
runs `command_middle`; hover shows a tooltip with `label || id`. When a command
is empty the module falls back to `$TERMINAL` / `$FILEMANAGER` / `$BROWSER`
(`bar/modules/Quicklinks.qml:78-100`). Gated by `quicklinks.enabled`.

## workspaces — `workspaces`

One pill per visible workspace; the active one is filled with the accent, occupied
ones are tinted, empty ones dimmed. Left-click dispatches a workspace switch
(`Hypr.workspace`). `show_empty` pads ids 1..`max`
(`bar/modules/Workspaces.qml:31-73`). Gated by `workspaces.enabled`.

## tasklist — `tasklist`

One tile per running app (grouped by `appId`) plus pinned apps from
`center.pinned`, with an active/running/idle tint and a running dot. Left-click
focuses (or minimises the focused window); middle-click closes the most-recent
window; right-click opens a `Minimise` / `Close window` popup menu; a pinned app
with no window launches it (`bar/modules/Tasklist.qml:145-174`).

## window — `window`

The focused window title, truncated to `window.max_length`, width
`window.width`. Hover shows `appId — full title`. Reads `Hyprland.activeToplevel`
(`bar/modules/ActiveWindow.qml:12-31`). Gated by `window.enabled`.

## updates — `updates`

A glyph plus the pending-update count, coloured by the check script's `class`
(`red`→error, `yellow`→warn). Runs `updates.script` on a repeating timer and
parses `{text,class,tooltip}`. Click runs `install_command` — both are restricted
to allowed roots under `~/.local` / the hyprtk tree for safety
(`bar/modules/Updates.qml:24-83`). Gated by `updates.enabled`.

## net — `net`

Two rows (RX and TX), each a glyph, a sparkline and a human-readable rate, fed by
`SysData` (`bar/modules/Net.qml:14-46`). No dedicated config block; not in the
shipped layout by default — add `"net"` to a section to show it.

## tray — `tray`

One glyph per StatusNotifier item, chosen by heuristics over the item's id/icon/title
(wifi, ethernet, bluetooth, volume, battery, …). Left-click activates (or, for
nm-applet, launches `nm-connection-editor`); middle-click `secondaryActivate`s;
right-click opens the native DBusMenu. See **[System Tray](System-Tray)**. Gated by
`tray.enabled`.

## kbstate — `kbstate`

Caps Lock and Num Lock glyphs, accent when on and dim when off, fed by
`kbleds.py` polled every 2 s (`bar/modules/KbState.qml:18-54`).

## notifications — `notifications`

A bell button with a red unread badge (capped at `9+`). Left-click toggles the
notification centre and marks everything read. See
**[Notifications](Notifications)**. Gated by `notifications.enabled`.

## clock — `clock`

The current time (`clock.format`) with a hover tooltip (`clock.date_format`).
Left-click opens the calendar popup when `clock.calendar` is true
(`bar/modules/Clock.qml:52-68`). Gated by `clock.enabled`.

## media — `media`

MPRIS transport controls (prev / play-pause / next) plus now-playing text,
preferring a **playing** player. Right-click raises the player. Reads the
`media` block (`bar/modules/Media.qml:17-121`). Not in the shipped layout —
add `"media"` to show it.

## sysmon — `sysmon`

Three metrics — CPU, RAM and disk usage — with colour thresholds (≥70 % warn,
≥90 % error). Left-click opens the System Monitor dialog (when `sysmon.monitor`),
hover shows the readouts (`bar/modules/SysMonitor.qml:31-69`). Gated by
`sysmon.enabled`.

## themer — `themer`

The Theme-Manager button. Left-click toggles `UiState.themerOpen`. Gated by
`themer.enabled`.

## settings — `settings`

The Settings button. Left-click toggles `UiState.settingsOpen`. Ungated.

## quicksettings — `quicksettings`

The quick-settings gear. Left-click toggles `UiState.quickSettingsOpen`. Gated by
`quicksettings.enabled`.

---

## Layout examples

```json
"layout": {
  "left":   ["start_button", "quicklinks", "tasklist", "window"],
  "center": ["workspaces"],
  "right":  ["updates", "sysmon", "kbstate", "clock", "notifications", "tray", "quicksettings"]
}
```

A media-forward bar:

```json
"layout": {
  "left":   ["start_button", "workspaces", "window"],
  "center": ["media"],
  "right":  ["net", "sysmon", "clock", "notifications", "tray", "quicksettings"]
}
```

---

## See also

- **[Configuration](Configuration)** — the `layout` and per-module blocks
- **[Settings Window](Settings-Window)** — the Modules page
- **[Panels](Panels)** and **[Menus](Menus)** — what the buttons open
