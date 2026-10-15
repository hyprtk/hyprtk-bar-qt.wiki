# Menus

hyprtk-bar-qt has three menus: the **start menu** (four layout variants), the
**arc menu** (a corner FAB), and the bar's **right-click menu**.

---

## Start menu

`surface/StartMenu.qml` — a full-screen overlay with four layout variants.
Opened by the `start_button` module (or `hyprtk-bar-qt-menu-toggle` /
`SIGUSR1`). Backdrop click or Escape closes it. IPC target `startmenu`.

The layout is chosen by `menu.layout` on the **Settings → Menu** page:

| Layout | Shape |
| --- | --- |
| **whisker** | Category sidebar · favourites strip + app list · recent pane |
| **win7** | Favourites + app list + "All Programs" · places list + search |
| **win11** | Pinned tile grid (6 columns) + recommended, switching to an "All apps" view |
| **plasma** | Three tabs — Applications · Computer (file browser) · Recently Used |

Each layout has its own accent (whisker = color5, win7/plasma = color4,
win11 = color6) and search metrics.

- **Apps source:** `DesktopEntries.applications`, filtered and sorted; the search
  matches name / generic name / comment / keywords / categories
  (`surface/StartMenu.qml:114-174`).
- **Categories sidebar:** All / Favorites / Recently Used plus the ordered
  categories.
- **Favourites & recents:** stored per-user in the `menu` config block. Toggling a
  favourite, recording a launch and clearing recents all call the backend
  `menu.py` (`favorite` / `unfavorite` / `record` / `clear-recents`). Empty
  favourites fall back to a default pinned set, empty recents to a default
  recommended set; recents are capped by `max_recents`.
- **Power bar (footer):** user chip, the "hyprtk-menu" caption, and Settings /
  Lock / Logout / Restart / Shutdown. Logout, restart and shutdown are guarded by
  a Yes/No confirmation. The commands come from `menu.power` (falling back to the
  legacy `menuPower`: `lock`, `logout`, `reboot`, `shutdown`, `suspend`,
  `hibernate`).
- **plasma Computer tab:** a file browser backed by `files.py list <path>`, with
  an XDG places list.

Config: `menu.{enabled,position,align,follow_bar,gap_in,gap_out,layout,width,height,sidebar_width,recents_width,show_recents,max_recents,favorites,recents,power}`.

---

## Arc menu

`surface/ArcMenu.qml` — a corner floating action button whose items fan out along
an arc (Android Material style). The FAB is always reachable while
`arcmenu.enabled`; left-click toggles the fan, **middle-click disables** the menu
(writing `{"arcmenu":{"enabled":false}}`). Opened from a keybind via
`hyprtk-bar-qt-arc-toggle` / `SIGUSR2`; IPC target `arcmenu`.

- **Position:** one of six edges/corners (`arcmenu.position`); the fan geometry is
  mapped per position.
- **Shape:** `circle` or `square`.
- **Geometry:** `radius`, `fab_size`, `item_size`, `margin`, `glyph_size`.
- **Colour:** `use_pywal` uses the accent/accent2; otherwise `fab_color` /
  `item_color`.
- **Items:** each has a `glyph`, a `command`, a `tooltip`, and an optional
  `action` (`settings` / `themer` / `clipboard`) that opens the matching surface.
- **Animation:** gated by `Config.uiAnimations` and `animations.mode`.

Config: `arcmenu.{enabled,position,shape,transparent,follow_bar,use_pywal,margin,radius,fab_size,item_size,animation_time,fab_icon,fab_glyph,glyph_size,fab_color,item_color,close_on_unfocus,close_on_click,items[]}`.

---

## Bar menu

Right-clicking anywhere on the bar opens a small context menu
(`surface/BarMenu.qml`), positioned under the cursor and clamped inside the bar.
It is state-driven (no IPC) and has three entries:

| Entry | Action |
| --- | --- |
| **Settings** | Opens the settings panel |
| **Reload** | Saves each desktop widget's on-screen rect, then reloads Quickshell |
| **About** | Opens the About panel |

Config: none (it is always available).

---

## See also

- **[Settings Window](Settings-Window)** — the Menu and Arc-Menu pages
- **[Configuration](Configuration)** — the `menu` and `arcmenu` blocks
