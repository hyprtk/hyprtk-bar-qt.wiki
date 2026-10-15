# Desktop Widgets

Desktop widgets are free-floating **layer-shell surfaces** on the desktop, separate
from the bar. Each is enabled and placed from the `widgets` block of the config
(edited on **Settings → Widgets**). There are seven: clock, resources, disk,
network, weather, sysinfo and the audio visualizer.

`surface/DesktopWidgets.qml` instantiates one widget per id whose
`Widgets.active(id)` is true (master `widgets.enabled` **and** the widget's own
`enabled`).

---

## The widgets

| id | Renders | Data |
| --- | --- | --- |
| `clock` | Digital, text (spelled) or analogue dials + date | `SystemClock` |
| `resources` | CPU / RAM / swap meters, CPU graph, temp + load | `WidgetData` |
| `disk` | Per-drive usage bars, aggregate read/write rate | `WidgetData` |
| `network` | Interface, IP, up/down rates, download graph | `WidgetData` |
| `weather` | Conditions + daily forecast (Open-Meteo) | `weather.py` |
| `sysinfo` | Host / OS / kernel / uptime / CPU / GPU / memory / disks | `sysinfo.py` |
| `visualizer` | cava audio spectrum (bars / wave / mirror / dots / glow) | `visualizer.py` |

### Per-widget options

Every widget shares a common set — `enabled`, `layer`, `position`
(`top-left`…`bottom-right`, or `free`), `margin_x`, `margin_y`, `width`, `height`
(0 = auto), `opacity`, `radius`, `padding`, `background`/`foreground`/`accent`
(`""` = inherit the theme), `scale`, and the snap keys
(`snap_group`/`snap_axis`/`snap_order`). Then each adds its own:

- **clock** — `style` (`digital`/`text`/`dials`), `theme`, `font`, `time_format`,
  `date_format`, `show_date`, `show_seconds`, `dial_count`, `ring_thickness`
- **weather** — `city`, `units` (`metric`/imperial), `refresh_minutes`,
  `forecast_days`, `show_icon/temp/condition/feels_like/humidity/wind/forecast`
- **visualizer** — `style`, `bars`, `sensitivity`, `smoothing`, `color_mode`
  (`pywal`/`accent`/`custom`/`gradient`), `color`, `gradient_from`/`gradient_to`,
  `peak_dots`, `orientation`, `fps`, `source` (`cava`/`synthetic`)
- **disk** — `show_bar`, `show_rates`, `drives_max`
- **network** — `interface`, `show_ip`, `show_rates`, `show_graph`
- **resources** — `show_cpu`, `show_cores`, `show_ram`, `show_swap`, `show_temp`,
  `show_load`
- **sysinfo** — `show_host/os/kernel/uptime/cpu/gpu/memory/disks`

The clock also loads an optional **widget theme** from
`~/.config/hyprtk-bar-qt/widget-themes/clock/<name>.json` (shipped: `default`,
`minimal`, `neon-dials`), merged under the widget's own block.

---

## The WidgetFrame base

Every widget extends `surface/widgets/WidgetFrame.qml`, a `PanelWindow`.

- **Placement** — `position` is either `"free"` (pixel `margin_x`/`margin_y`) or
  one of nine anchors; the effective position follows **move override →
  snap-group override → widget config**.
- **Chrome** — a translucent rounded `Rectangle` (`radius`, `opacity`), an
  optional accent border (`widgets.border`) that can animate in step with the
  bar, and a padded content column. `widgets.transparent` hides the background;
  `widgets.border` toggles the border.
- **Theming** — colours resolve from the bar's **resolved theme** (manual /
  imported / pywal), so a widget repaints when the bar theme changes; per-widget
  `background`/`foreground`/`accent` overrides win.
- **Scale** — a manual `scale` plus an automatic `snapScale` while grouped.

### The boundary

Widgets stay inside an area inset **`barHeight + 3` px from every screen edge**
(`WidgetFrame.qml:128`) — so they never sit under the bar or hang off an edge.
The same inset is applied when dragging (in `WidgetMove`) and when snapping (in
`WidgetLayout`).

---

## Snap groups

Set `snap_group` on two or more widgets to make them lay out as an aligned group;
within a group, `snap_order` sets the sequence and `snap_axis`
(`horizontal`/`vertical`) the direction. `WidgetLayout` groups them, sizes each
cell to the widest/tallest member (scaling each widget between 0.4× and 2× to
fit), anchors the group on its first member and clamps the whole group inside the
usable area. The shipped config groups five widgets into `g1` (vertical).

---

## Free-drag move mode

Widgets can be dragged with **Super + Shift + left mouse** — but because a
`keyboard_mode=none` layer surface never sees the modifier, the drag is driven
from the compositor. Add these binds (they are in **[Installation](Installation)**):

```
bind  = SUPER SHIFT, mouse:272, exec, hyprtk-bar-qt-widget-move start
bindr = SUPER SHIFT, mouse:272, exec, hyprtk-bar-qt-widget-move stop
```

- The helper writes `start` / `stop` to a **FIFO** under `$XDG_RUNTIME_DIR`; the
  bar watches it (`backend/hyprtk_bar_qt/widget_move.py`, `data/WidgetMove.qml`).
- While moving, the bar hit-tests the cursor against the widgets, tracks the cursor
  manually (`hyprctl cursorpos`), and clamps each widget to the boundary.
- On drop, the position is saved to the config; if the widget lands near another
  (within 40 px) it **joins that group**, otherwise it detaches. Saves are atomic.

Bar right-click → **Reload** also snapshots the current widget rectangles before
reloading Quickshell.

---

## Telemetry

The sampled widgets (resources / disk / network) share **one** backend stream:
`WidgetData` runs `monitor.py` for just the pages the active widgets need and
exposes the latest sample plus 60-point histories (`data/WidgetData.qml:19-85`).
Weather and the visualizer run their own one-shot / streaming backends
(`weather.py`, `visualizer.py`). All backends are Qt-free and unit-tested.

---

## See also

- **[Configuration](Configuration)** — the `widgets` block
- **[Settings Window](Settings-Window)** — the Widgets page
- **[Theming](Theming)** — widgets follow the resolved theme
