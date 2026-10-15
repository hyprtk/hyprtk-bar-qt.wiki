# Settings Window

`surface/Settings.qml` is a centred layer-shell panel that edits the Qt bar's own
config (`~/.config/hyprtk-bar-qt/config.json`) — **not** the GTK bar's. Opened
from the `settings` module, the bar's right-click menu, or the start menu's
footer gear; IPC target `settings`.

Every change is written through the backend's atomic read-modify-write merge, so
Settings, the Themer and `Config.qml` never clobber each other. Edits are
debounced (200 ms) and applied live.

The panel has **nine pages**:

| Page | Controls |
| --- | --- |
| **Bar** | Position (top/bottom), height, width (`%` or px), align, gap_in/gap_out, radius, border width, opacity |
| **Themes** | Source (`pywal`/`imported`/`manual`/`""`), installed-theme picker, name, background/foreground/accent, border animation, live swatches |
| **Fonts** | Family (`Qt.fontFamilies()`), size, icon size, quicklink icon size |
| **Animations** | Animated border, mode (low/high/custom), custom speed, UI animations |
| **Arc Menu** | Enable, position, shape, radius, FAB/item sizes, margin, animation, glyph, pywal/colours, close behaviour, and an **item editor** (glyph/command/tooltip/action, reorder, add/remove) |
| **Menu** | Enable, follow-bar, layout (whisker/win7/win11/plasma), position/align/gaps, width/height, sidebar/recents widths, show recents, max recents, power commands, favourites add/remove |
| **Quicklinks** | Enable, plus a link editor (icon/command/right-command, add/remove) |
| **Modules** | All 16 module ids — per-module **Enabled** checkbox, Off/Left/Centre/Right placement, up/down reorder, and accordion options for workspaces/clock/media/updates/window/tray/notifications |
| **Widgets** | Master `enabled`/`transparent`/`border`, then all seven widgets — On, 9-position + `free`, opacity, and per-widget options (layer/X/Y/W/H/radius/pad/scale/snap/palette) |

---

## Notes

- The **Themes** page routes through `ThemeSync` (so the rofi variant follows) and
  the **Widgets** page keeps desktop-widget opacity in step with the bar opacity.
- The **Modules** page special-cases the start button (`center.start_button`).
- Because the settings panel edits the structured blocks, the legacy flat keys
  stay untouched and remain valid fallbacks. See **[Configuration](Configuration)**
  for the full schema.

---

## See also

- **[Configuration](Configuration)** — what the panel writes
- **[Theming](Theming)** — the Theme Manager (a separate panel)
- **[Modules](Modules)** — module ids and options
