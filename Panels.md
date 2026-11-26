# Panels

Beyond the bar itself, hyprtk-bar-qt renders a set of layer-shell panels and
popups. Each is a singleton-driven surface: `UiState` holds one `*Open` flag per
surface, and most expose an `IpcHandler` so a keybind can toggle them. The
**settings** and **themer** panels have their own pages
(**[Settings Window](Settings-Window)**, **[Theming](Theming)**); this page covers
the rest.

---

## Quick settings

`surface/QuickSettings.qml` — a flyout with volume, mic, brightness, Wi-Fi and
Bluetooth, plus Settings and Lock shortcuts. Opened by the `quicksettings` module;
IPC target `quicksettings`. It auto-closes when the Settings panel opens, and
re-probes every 5 s while visible.

| Control | Read | Write |
| --- | --- | --- |
| Volume | `wpctl get-volume @DEFAULT_AUDIO_SINK@` | `wpctl set-volume` / `set-mute` |
| Mic | `wpctl` on `@DEFAULT_AUDIO_SOURCE@` | `wpctl set-volume` / `set-mute` |
| Brightness | `brightnessctl -m` (backlight) | `brightnessctl set`, or `hyprctl hyprsunset gamma` fallback |
| Wi-Fi | `nmcli radio wifi` | `nmcli radio wifi on|off` |
| Bluetooth | `bluetoothctl show` | `rfkill unblock bluetooth; bluetoothctl power on|off` |

Missing binaries simply disable that control (see **[Portability](Portability)**).

---

## System Monitor

`surface/SysMonitor.qml` — a Mission-Center-style resource dialog. Opened by
left-clicking the `sysmon` module (when `sysmon.monitor`); IPC target `sysmon`.
The backend (`monitor.py`) runs **only while the dialog is open**.

Pages (subset from `sysmon.pages`):

| Page | Shows |
| --- | --- |
| **CPU** | Overall + temperature graphs, load/processes/threads/uptime/freq/model, per-core meters |
| **Memory** | Usage + swap graphs, totals/buffers/cached, DIMM-slot cards |
| **Disks** | Usage/read/write graphs, totals, clickable per-drive cards |
| **Network** | Download/upload graphs, interface/type/IP, per-interface rows |
| **GPU** | Util + VRAM graphs, model info, temp/power/fan (or "unavailable") |
| **Apps** | User/system apps and processes, with Launch / Kill / Force-kill |

The Apps page is gated: the expensive process walk only runs at the Apps page,
and the backend is restarted when crossing that boundary
(`data/MonitorData.qml:163-184`).

---

## Clipboard

`surface/Clipboard.qml` — an in-bar clipboard history (it replaced the old
`cliphist` + rofi popup). Opened by the `cliphist` quicklink, the `clipboard` arc action, or
`hyprtk-bar-qt-clipboard-toggle` / `SIGHUP`; IPC target `clipboard`.

- Search filters the entries by their `info` line.
- Clicking an entry copies it (text, or an image via `wl-copy --type`).
- `×` deletes one entry; **Clear all** arms a 3-second confirm then wipes the
  history.
- Backend: `clipboard.py` wraps `cliphist list/decode` → `wl-copy`,
  `delete`, `wipe`.

---

## Calendar

Left-clicking the `clock` module (when `clock.calendar`) opens a month calendar
popup (`components/BarCalendar.qml`) anchored to the clock. Prev/next navigate
months; the popup state lives in the `Cal` singleton.

---

## About

`surface/About.qml` — a centred About box, opened from the bar menu's **About**
entry. It shows the product blurb and, while visible, probes the version of the
bar (`hyprtk_bar_qt.__version__`), Qt (`qmake6`/`qmake`/`qtpaths6`) and
Quickshell (`qs --version`).

---

## Bar menu

Right-clicking the bar opens a three-entry context menu (Settings / Reload /
About) — see **[Menus](Menus)**.

---

## Toggle summary

| Surface | IPC target | Trigger |
| --- | --- | --- |
| Quick settings | `quicksettings` | gear module |
| Settings | `settings` | settings module / bar menu / start-menu gear |
| System monitor | `sysmon` | left-click the sysmon module |
| Clipboard | `clipboard` | cliphist quicklink · `-clipboard-toggle` · `SIGHUP` |
| Themer | `themer` | themer module / wallpaper quicklink · `-themer-toggle` |
| Notification centre | `notifications` | bell module |
| About | `about` | bar menu → About |
| Start menu | `startmenu` | start button · `-menu-toggle` · `SIGUSR1` |
| Arc menu | `arcmenu` | corner FAB · `-arc-toggle` · `SIGUSR2` |

---

## See also

- **[Settings Window](Settings-Window)** — the settings panel
- **[Theming](Theming)** — the Theme Manager panel
- **[Modules](Modules)** — the buttons that open these surfaces
