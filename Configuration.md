# Configuration

hyprtk-bar-qt is driven by a single JSON file,
`~/.config/hyprtk-bar-qt/config.json`, owned entirely by the Qt bar. It is
separate from the GTK `hyprtk-bar`'s config (which is read **once**, on first run,
only to seed this one). Everything in the **Settings** and **Themer** panels
writes back here (see **[Settings Window](Settings-Window)**).

Most users never edit the file by hand — the panels do. This page is the
reference for its schema.

---

## The file model

The file carries two overlapping key families:

- **Structured blocks** — `position`, `height`, `layout{}`, `theme{}`,
  `widgets{}`, per-module blocks, … — the real bar schema. Read by
  `data/BarConfig.qml`, written by the **Settings**/**Themer** panels through
  `backend/hyprtk_bar_qt/barsettings.py`.
- **Legacy flat keys** — `clockFormat`, `layoutLeft`, `themeSource`,
  `quicklinkLinks`, `arcMenuPosition`, `menuPower`, `sysmonInterval`, `uiAnimations`,
  `border_width`, … — kept for GTK parity / back-compat and read only as
  **fallbacks**. `config/Config.qml` loads/saves this set.

**Every write is a merge.** The Settings/Themer panels and `Config.qml` both go
through `barsettings.py set --json`, which does an atomic **read-modify-write
deep merge** (temp file + `os.replace`). That means the flat keys never clobber
the structured blocks, and vice versa. When both forms exist the **structured
block wins**.

`bar/data/BarConfig.qml` watches the file (`watchChanges`), so edits appear live
without restarting the bar.

---

## Top-level keys

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `position` | string | `"top"` | `top` / `bottom` — bar anchors and popup side |
| `height` | int | `38` | Bar height (px); also the reserved `exclusiveZone` |
| `gap_in` | int | `0` | Gap between bar and windows |
| `gap_out` | int | `0` | Gap between bar and screen edge |
| `radius` | int | `12` | Bar corner radius |
| `opacity` | real | `0.92` | Bar opacity (`≥0` overrides the theme opacity) |
| `width` | string \| int | `"75%"` | `%` or px |
| `align` | string | `"center"` | `left` / `center` / `right` |
| `use_pywal` | bool | `true` | Legacy flag; only seeds the default theme `source` |
| `monitors` | string \| array | `"primary"` | `primary` \| `all` \| `["eDP-1", …]` |
| `border_width` | int | `2` | Border width for the bar and every panel |

---

## Blocks

### `theme`

| Key | Default | Meaning |
| --- | --- | --- |
| `source` | `"pywal"` | `pywal` \| `imported` \| `manual` \| `""` (→ pywal) |
| `theme_name` | — | Name of an applied bar theme (drives the rofi variant) |
| `background` / `foreground` / `accent` | `#1e1e2e` / `#e5e7eb` / `#c084fc` | Manual/imported colours |
| `border_animation` | `true` | Animate the accent border |

See **[Theming](Theming)**.

### `animations`

| Key | Default | Meaning |
| --- | --- | --- |
| `mode` | `"high"` | `low` \| `high` \| `custom` — border-animation period |
| `speed` | `15` | Used in `custom` mode (`period = max(200, 4000/speed)`) |

### `font`

| Key | Default | Meaning |
| --- | --- | --- |
| `family` | `""` | `""` = follow the bar's own font |
| `size` | `12` | Base font size; panels scale their metrics from 12 px |
| `icon_size` | `0` | Module-icon px; `0` = auto (`fontSize × 1.25`) |

### `layout`

| Key | Default | Meaning |
| --- | --- | --- |
| `left` | `["start_button","quicklinks","tasklist","window"]` | Modules in the left section |
| `center` | `["workspaces"]` | Centre section |
| `right` | `["updates","sysmon","kbstate","clock","notifications","tray","quicksettings"]` | Right section |

Values are module ids (see **[Modules](Modules)**). The structured `layout.*`
wins over the legacy `layoutLeft/Center/Right`.

### `themer`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the Theme Manager button |
| `wallpaper_dir` | `""` | `""` = `~/Pictures/Wallpapers` |

### `quicklinks`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the quicklinks row |
| `glyph_font` | `"Symbols Nerd Font"` | Glyph font (also seeds the module glyph font) |
| `glyph_color` | `"accent"` | `accent` \| explicit colour |
| `icon_size` | `0` | `0` = auto |
| `links[]` | — | Each: `id`, `label`, `icon`, `command`, `command_right`, `command_middle` |

Special link ids/actions: `wallpaper`/`action:"themer"` opens the Theme Manager;
`cliphist`/`action:"clipboard"` opens the clipboard history.

### `center`

| Key | Default | Meaning |
| --- | --- | --- |
| `start_button` | `true` | Show the start button |
| `start_icon` / `start_glyph` | — | Start-button icon/glyph |
| `start_command` | — | Alternative start command |
| `pinned[]` | `[]` | Pinned tasklist apps |

### `workspaces`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the module |
| `show_empty` | `true` | Pad workspace ids 1..`max` |
| `max` | `5` | Highest workspace id shown |

### `clock`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the module |
| `format` | `"%H:%M"` | strftime-style time format |
| `date_format` | `"%a %d %b"` | Tooltip date format |
| `calendar` | `true` | Click opens the calendar popup |

### `sysmon`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the bar module |
| `interval` | `2` | Sample interval (s) for the bar sparklines |
| `disk_path` | `"/"` | Mount point for the disk readout |
| `monitor` | `true` | Click opens the System Monitor dialog |
| `data_points` | `60` | Graph history length |
| `network_iface` | `"auto"` | `auto` or an interface name |
| `pages[]` | `["cpu","memory","disks","network","gpu","apps"]` | Dialog pages |

### `updates`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the module |
| `interval` | `60` | Check interval (s), min 30 |
| `script` | `~/.local/share/hyprtk-bar-qt/scripts/updates.sh` | Update-count script |
| `install_command` | `…/installupdates.sh` | Run on click |

### `window`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the active-window title |
| `max_length` | `60` | Truncation length |
| `width` | `250` | Preferred width (px) |

### `tray`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the system tray |
| `icon_size` | `20` | Item glyph size |
| `reset_nm_applet` | `true` | (parity flag; nm-applet always opens `nm-connection-editor` on left-click) |

### `quicksettings`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Show the quick-settings button |

### `notifications`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Own the notifications daemon |
| `max_stored` | `50` | History cap |
| `default_timeout` | `5000` | Toast timeout (ms) |

### `arcmenu`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `false` | Show the corner FAB |
| `position` | `"bottom-left"` | One of 6 corner/edge positions |
| `shape` | `"circle"` | `circle` \| `square` |
| `transparent`, `follow_bar`, `use_pywal` | — | Appearance flags |
| `margin` / `radius` / `fab_size` / `item_size` | `24` / `140` / `56` / `48` | Geometry |
| `animation_time` | `300` | Fan animation (ms) |
| `fab_icon` / `fab_glyph` / `glyph_size` | — | FAB icon |
| `fab_color` / `item_color` | `#C084FC` / `#22D3EE` | When not pywal |
| `close_on_unfocus` / `close_on_click` | `false` / `true` | Close behaviour |
| `items[]` | — | Each: `glyph`, `command`, `tooltip`, `action` (`settings`/`themer`/`clipboard`) |

### `menu`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Enable the start menu |
| `position` / `align` / `follow_bar` | `auto` / `left` / `true` | Placement |
| `gap_in` / `gap_out` | `0` | Gaps |
| `layout` | `"whisker"` | `whisker` \| `win7` \| `win11` \| `plasma` |
| `width` / `height` | `920` / `580` | Panel size |
| `sidebar_width` / `recents_width` | `180` / `264` | Column widths |
| `show_recents` / `max_recents` | `true` / `10` | Recents |
| `favorites[]` / `recents[]` | `[]` | Stored by the menu backend |
| `power{}` | — | `lock`/`logout`/`reboot`/`shutdown`/`suspend`/`hibernate` commands |

### `widgets`

Master keys `enabled`, `transparent`, `border`, then one block per widget id
(`clock`, `weather`, `visualizer`, `disk`, `network`, `resources`, `sysinfo`).
See **[Desktop Widgets](Desktop-Widgets)** for the full per-widget option set.

### `media`

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | — | Show the MPRIS module |
| `show_controls` / `show_text` | `true` | Transport controls / now-playing text |
| `max_length` / `text_width` | `48` / `180` | Text truncation / width |

---

## Legacy flat keys

Still read as fallbacks (the structured block wins when present). `config/Config.qml`
loads and re-writes exactly these:

| Flat key | Structured equivalent |
| --- | --- |
| `clockFormat` | `clock.format` |
| `fontFamily` | `font.family` |
| `fontSize` | `font.size` |
| `layoutLeft` / `layoutCenter` / `layoutRight` | `layout.{left,center,right}` |
| `themeSource` / `themeName` / `themeBackground` / `themeForeground` / `themeAccent` | `theme.{source,theme_name,background,foreground,accent}` |
| `quicklinksLinks` | `quicklinks.links` |
| `arcMenuPosition` / `arcMenuItems` | `arcmenu.position` / `arcmenu.items` |
| `menuPower` | `menu.power` |
| `sysmonInterval` / `sysmonDataPoints` / `sysmonDiskPath` / `sysmonNetworkIface` / `sysmonPages` | `sysmon.*` |
| `wallpaperDir` | `themer.wallpaper_dir` (the flat key is the one actually read) |
| `uiAnimations` / `animationDuration` | (no block — consumed directly) |

---

## Example

```json
{
  "position": "top",
  "height": 38,
  "width": "75%",
  "align": "center",
  "radius": 12,
  "opacity": 0.76,
  "monitors": "primary",
  "theme":  { "source": "pywal", "border_animation": true },
  "font":   { "family": "", "size": 12, "icon_size": 0 },
  "layout": { "left": ["start_button","quicklinks","tasklist","window"],
              "center": ["workspaces"],
              "right": ["updates","sysmon","kbstate","clock","notifications","tray","quicksettings"] },
  "menu":   { "enabled": true, "layout": "whisker" },
  "widgets": { "enabled": true, "border": true, "clock": { "enabled": true, "style": "digital" } }
}
```

---

## See also

- **[Modules](Modules)** — every module id you can place in `layout`
- **[Theming](Theming)** — the `theme` block and the Theme Manager
- **[Desktop Widgets](Desktop-Widgets)** — the `widgets` block in full
- **[Settings Window](Settings-Window)** — the UI that edits all of this
