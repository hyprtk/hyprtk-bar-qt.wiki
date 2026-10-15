# Development

hyprtk-bar-qt is **QML presentation + a toolkit-free Python backend**. Backend
modules never import Qt/PySide, so their logic is testable headlessly. This page
covers the project layout, running from source, the test suite and the roadmap.

---

## Project layout

```
shell.qml                 Quickshell entry — bar per screen + surfaces
bar/  modules/            the panel and its 16 modules
surface/  widgets/        flyouts, panels, dialogs and desktop widgets
components/               themed QtQuick Controls wrappers (T*) + Sparkline, MeterBar, …
theme/ config/ state/     singletons: Theme, Config, UiState
data/                     singletons: BarConfig, SysData, MonitorData, NotifyData, Widgets, …
backend/hyprtk_bar_qt/    stdlib-only Python (paths, sysmon, monitor, monitor_data, weather, …)
bin/                      launcher + keybind helpers
tests/                     stdlib unittest suite
Makefile  install.sh      build helpers
```

The **backend** is where the compute lives: `/proc` sampling (`sysmon.py`,
`monitor.py`, `monitor_data.py`), cliphist (`clipboard.py`), menu storage
(`menu.py`), weather (`weather.py`), cava parsing (`visualizer.py`), theme
decoding (`theme_import.py`, `themes.py`), wallpapers/thumbs (`wallpapers.py`),
widget layout (`widgets_layout.py`) and the Config writers (`barsettings.py`).
Every module exposes pure helpers plus a `main(argv)` CLI.

---

## Run from source

```sh
./bin/hyprtk-bar-qt            # resolves symlinks, runs the config migration, then `qs -p <root>`
qs -p /path/to/hyprtk-bar-qt   # explicitly
```

`make` targets:

| Target | Does |
| --- | --- |
| `make run` | `qs -p "$(CURDIR)"` |
| `make test` | `python3 -m unittest discover -s tests -v` |
| `make install` | `./install.sh` |

---

## Tests

The suite is pure `unittest` (stdlib) and runs headlessly — no compositor, no Qt:

```sh
make test
```

It covers the backend helpers, e.g. `test_sysmon.py` (CPU/byte-rate/mem maths,
reader guards), `test_monitor.py` (`fmt_*`, memory shape, `dmidecode` parsing,
sampler page filtering), plus `test_widgets.py` (weather, visualizer, snap layout
and drop, position/opacity), `test_themer_backends.py`, `test_themes.py`,
`test_wallpapers.py`, `test_menu.py`, `test_clipboard.py`, `test_barsettings.py`
and more.

---

## Helper scripts

`bin/` holds the launcher and the keybind helpers. The IPC toggles resolve the
**running** instance root via `pgrep -a qs`, so they work from a dev checkout as
well as the install dir:

| Script | Action |
| --- | --- |
| `hyprtk-bar-qt` | Launcher (`qs -p <root>`) |
| `hyprtk-bar-qt-menu-toggle` | Toggle the start menu |
| `hyprtk-bar-qt-arc-toggle` | Toggle the arc menu |
| `hyprtk-bar-qt-clipboard-toggle` | Toggle the clipboard history |
| `hyprtk-bar-qt-settings-toggle` | Toggle settings |
| `hyprtk-bar-qt-themer-toggle` | Toggle the Theme Manager |
| `hyprtk-bar-qt-widget-move` | Widget move start/stop (FIFO) |

---

## Versioning & status

The version lives in `backend/hyprtk_bar_qt/__init__.py` (`__version__`, currently
`0.41.10`) and is mirrored by the `CHANGELOG.md` history. The `pyproject.toml`
takes the version dynamically from that module, and it has **no dependencies**.

> Note: `derivation.nix` still carries an older version string — a known drift to
> tidy when packaging Nix.

There is **no CI** configured; the gate is `make test` plus a live run under
Hyprland.

---

## Roadmap

The Qt rewrite reached feature parity with the retired GTK bar. Recent work
(`CHANGELOG.md`) has been polish: the full lock-screen Themer page, routing the
Lock action through `lock.sh`/hyprlock, widget-movement/boundary fixes, the System
Monitor Apps page, and a full security/perf/look-and-feel review at 0.41.0.
Deliberate differences from the GTK bar remain: the QML shell uses colour tokens
instead of the GTK CSS builders, and it does not generate GTK themes.

Possible future work: MPRIS enhancements, extended start-menu Places, and further
visual parity.

---

## See also

- **[Architecture](Architecture)** — the QML/Python split
- **[Installer Internals](Installer-Internals)** — the install flow
- **[Bundling](Bundling)** — vendored assets
