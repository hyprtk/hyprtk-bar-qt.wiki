# Architecture

hyprtk-bar-qt is a **Quickshell (QML) app with a toolkit-free Python backend**.
Quickshell owns the Wayland layer-shell surfaces and the client-side Qt services
(Hyprland IPC, SNI tray, MPRIS, notifications, PipeWire); QML renders everything;
any logic that is awkward in QML lives in `backend/hyprtk_bar_qt/`, a **stdlib-only
Python package that never imports Qt/PySide** and so is unit-testable headlessly.
This page is the principal-level map. For the install side see
**[Installer Internals](Installer-Internals)**.

---

## The shape of the shell

`shell.qml` is the `ShellRoot`. It instantiates three bridge singletons
(`SignalBridge`, `ThemeSync`, `LockSync`), renders one `PanelWindow` per selected
screen (each hosting `bar/Bar.qml`), and instantiates every surface — quick
settings, settings, arc menu, bar menu, start menu, themer, system monitor,
notification centre, clipboard, about and the desktop-widget scope
(`shell.qml:21-82`). The notification toasts load conditionally, unless
`HYPRTK_BAR_QT_NOTIFICATIONS=0` (`shell.qml:84-87`).

```mermaid
flowchart TD
    SHELL["shell.qml (ShellRoot)"] --> BRIDGE["SignalBridge · ThemeSync · LockSync"]
    SHELL --> SCREENS["_screens() — monitors selector"]
    SCREENS --> W1["PanelWindow (primary)"]
    SCREENS --> W2["PanelWindow (other)"]
    W1 --> BAR["Bar.qml — left | center | right"]
    SHELL --> SURF["surfaces: QuickSettings · Settings · ArcMenu · BarMenu · StartMenu · Themer · SysMonitor · NotificationCenter · Clipboard · About · DesktopWidgets"]
    SHELL --> NOTIF["Notifications (Loader)"]
    BAR --> MODS["bar/modules/*.qml"]
```

- **One bar per screen** — `_screens()` reads `BarConfig.monitors` (`"primary"` |
  `"all"` | `["CONNECTOR", …]`) and feeds a `Variants` model (`shell.qml:27-43`).
- **Bar width / insets are shared with every popup** — `BarGeom.qml` parses the
  `width` (`%` or px) and derives left/right insets from `align`
  (`data/BarGeom.qml:13-34`).
- **The panel reserves its zone** — `exclusiveZone: barHeight + gapIn + gapOut`
  (`shell.qml:63`), transparent window, `Bar.qml` draws the translucent rounded
  panel (`bar/Bar.qml:21-32`).

---

## QML renders; Python computes

The split is deliberate: **backend modules never import Qt**, so their logic runs
and is tested without a compositor. QML drives them over Quickshell `Process`
(JSON Lines on stdout) and receives the reverse direction through `IpcHandler`.

```mermaid
sequenceDiagram
    autonumber
    participant P as Python backend (monitor.py · sysmon.py · …)
    participant Q as QML singleton (SysData · MonitorData · WidgetData)
    participant V as QML views
    P-->>Q: one JSON object per line (stdout)
    Q->>Q: JSON.parse → latest sample + rolling histories
    Q->>V: property bindings update
```

- **Forward (QML → Python):** `SysData` runs `sysmon.py` (`data/SysData.qml:36-62`);
  `MonitorData` runs `monitor.py` only while the monitor dialog is open
  (`data/MonitorData.qml:80-106`); `WidgetData` runs `monitor.py` for the sampled
  desktop widgets (`data/WidgetData.qml:47-64`); `KbState` runs `kbleds.py`;
  `VisualizerWidget` runs `visualizer.py`; `WeatherWidget` runs `weather.py`.
  Each line is parsed by a `SplitParser`.
- **Reverse (Python → QML):** external keybind helpers call
  `qs ipc call <target> toggle`, handled by `IpcHandler`s (`shell`, `startmenu`,
  `arcmenu`, `clipboard`, `settings`, `themer`, `sysmon`, `quicksettings`,
  `notifications`, `about`). The toggle helpers in `bin/` resolve the running
  instance with `pgrep -a qs`.

```mermaid
flowchart LR
    KEY["Hyprland keybind"] --> H["bin/hyprtk-bar-qt-*-toggle"]
    H -->|"qs ipc call"| IPC["IpcHandler (target)"]
    IPC --> UI["UiState.*Open"]
    UI --> SURF["surface/*.qml visibility"]
```

---

## Signals and bridges

External signals (for keybinds that predate the IPC helpers) are handled by
`SignalBridge`, which runs `signal_bridge.py` and maps POSIX signals to surfaces
(`data/SignalBridge.qml:19-35`, backend `signal_bridge.py`):

| Signal | Surface |
| --- | --- |
| `SIGUSR1` | start menu |
| `SIGUSR2` | arc menu |
| `SIGHUP` | clipboard history |

Other bridges instantiated at the shell root:

- **`ThemeSync`** — writes the theme (both the flat overrides and the nested
  `theme{}` block) through the backend in one atomic patch, then re-links the rofi
  variant (`data/ThemeSync.qml:25-64`).
- **`LockSync`** — watches `~/.cache/wal/colors.json` and re-tints the active
  locker (`data/LockSync.qml:20-33`).

Notifications do **not** shell out to Python — the daemon, history and unread
state live entirely in QML via `Quickshell.Services.Notifications`
(`data/NotifyData.qml`).

---

## Singletons

Quickshell singletons avoid QtQuick name clashes (the theme is `Theme`, not
`Palette`; UI state is `UiState`, not `State`).

| Singleton | Role |
| --- | --- |
| `Theme` (`theme/Theme.qml`) | Resolved palette: live pywal + config overrides; exposes `background/foreground/accent/accent2/dim/err/warn` and opacity tokens |
| `Config` (`config/Config.qml`) | The Qt-only settings (flat keys) — loads/saves via `barsettings.py` (merge) |
| `BarConfig` (`data/BarConfig.qml`) | Read-only view of the bar's structured config blocks + font/icon helpers |
| `UiState` (`state/UiState.qml`) | One `*Open` bool per surface + `barMenuX` |
| `Chrome` (`data/Chrome.qml`) | Border-animation gate + period, shared by the bar and every panel |
| `BarGeom` (`data/BarGeom.qml`) | Bar width/insets shared with popups |
| `BarAnchors` (`data/BarAnchors.qml`) | Per-module window-relative anchors for the popups |
| `Hypr` (`data/Hypr.qml`) | Hyprland dispatch-syntax shim (Lua vs legacy) |
| `SysData` / `MonitorData` / `WidgetData` | Python telemetry streams |
| `NotifyData` | Notification daemon + history + unread |
| `Widgets` / `WidgetLayout` / `WidgetMove` | Desktop-widget config, snap groups, move mode |
| `Tooltips` / `PopupMenu` / `Cal` | Shared backing state for the bar-level popups |

---

## Dependencies, in layers

1. **Quickshell + Qt6** (system, required): `quickshell`, QtQuick,
   QtQuick.Layouts, QtQuick.Controls.Basic, Qt6 SVG. Layer-shell placement comes
   from Quickshell itself — there is **no** `gtk4-layer-shell`.
2. **Python 3.10+** (stdlib only) for the backend. The venv exists solely to run
   the bundled **pywal16** `wal` (pure Python, run via `PYTHONPATH` — no pip, no
   build, no network).
3. **Optional feature binaries** (each degrades gracefully): `nmcli`,
   `bluetoothctl`, `wpctl`, `brightnessctl`, `hyprsunset`, `dmidecode`, `lspci`,
   `cliphist` + `wl-clipboard`, `rofi`, `cava`, ImageMagick/Pillow, `matugen`,
   `awww`/`swww`, papirus-folders, `pkexec`.

---

## Project layout

```
shell.qml                     Quickshell entry — bar per screen + surfaces
bar/
  Bar.qml                     the panel + module row (left/center/right)
  modules/                    one QML file per bar module (16)
surface/
  QuickSettings.qml           volume/brightness/Wi-Fi/Bluetooth flyout
  Settings.qml                settings panel (centred layer-shell)
  ArcMenu.qml                 corner FAB item arc (IPC-toggleable)
  BarMenu.qml                 bar right-click menu
  StartMenu.qml               start menu (whisker/win7/win11/plasma)
  Themer.qml                  Theme Manager (wallpaper, pywal, rofi, themes, lock, icons, …)
  SysMonitor.qml              Mission Center-style system monitor dialog
  NotificationCenter.qml      notification history panel (bell)
  Notifications.qml           transient toast stack
  Clipboard.qml               cliphist history (search/copy/delete/wipe)
  About.qml                   about panel
  DesktopWidgets.qml          instantiates the enabled desktop widgets
  widgets/                    WidgetFrame + the 7 desktop widgets
components/                   themed QtQuick Controls wrappers (T*) + Sparkline, MeterBar, …
theme/Theme.qml               singleton: live pywal + config colours
config/Config.qml             singleton: Qt-only settings
state/UiState.qml             singleton: which surface is open
data/                         singletons: BarConfig, SysData, MonitorData, NotifyData, Widgets, …
backend/hyprtk_bar_qt/        stdlib-only Python (never imports Qt)
bin/                          launcher + keybind helpers
tests/                        stdlib unittest suite
install.sh                    install into the Quickshell config dir
```

The backend is intentionally Qt-free so it can be unit-tested: `HyprIPC`-style
concerns are handled by Quickshell's own services on the QML side, while process
walking, `/proc` sampling, weather, cava parsing, theme decoding, cliphist, menu
storage and widget layout all live in Python.

---

## See also

- **[Configuration](Configuration)** — the JSON the whole thing is driven by
- **[Modules](Modules)** — the widget catalogue
- **[Desktop Widgets](Desktop-Widgets)** — the second layer of surfaces
- **[Development](Development)** — layout, running from source, tests
