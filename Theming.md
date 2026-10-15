# Theming

hyprtk-bar-qt follows the desktop palette **live**. By default it reads the pywal
palette, so changing the wallpaper re-tints the bar, every panel and every desktop
widget with no restart. You can also abandon pywal for one of the nine bundled
**bar themes**, an **imported** waybar theme, or a **manual** colour set — all
driven from the Theme Manager panel (`surface/Themer.qml`).

---

## How a colour is resolved

`theme/Theme.qml` resolves each token in this order:

1. **hyprtk-bar-qt's own overrides** — `Config.themeSource/themeName/themeBackground/…`
2. the config **`theme{}` block**
3. **live pywal** — `~/.cache/wal/colors.json`

The palette is read from `~/.cache/wal/colors.json` (watched). The key tokens:

| Token | Source |
| --- | --- |
| `background` | override → `special.background` (pywal) or `theme.background` → `#1e1e2e` |
| `foreground` | override → pywal / `theme.foreground` → `#e5e7eb` |
| `accent` | override → pywal `color5` (or `color4`) → `#c084fc` |
| `accent2` | pywal `color6` → `#22d3ee` |
| `dim` | pywal `color8` |
| `err` | pywal `color1` |
| `warn` | pywal `color3` |
| `barOpacity` / `panelOpacity` / `panelOpacityStrong` | derived from `opacity` |

`accent2`, `dim`, `err` and `warn` are **always pywal** — they are not
overridable, so state colours stay meaningful whatever theme you pick.

---

## `theme.source`

| Value | Bar colours | rofi variant |
| --- | --- | --- |
| `pywal` (default) | live pywal palette | `hyprtk-pywal.rasi` |
| `imported` | an imported waybar theme's resolved bg/fg/accent | `<theme_name>.rasi` |
| `manual` | the `theme{}` block colours | `<theme_name>.rasi` |
| `""` | falls back to pywal | `hyprtk-pywal.rasi` |

Applying a theme goes through **`ThemeSync`**, which writes both the flat
overrides and the nested `theme{}` block in **one atomic patch** (so nothing is
clobbered), then re-links the rofi variant via `sync-rofi-theme.sh`
(`data/ThemeSync.qml:25-64`). "Follow pywal" clears the overrides.

---

## Bar themes

The **Bar Themes** page lists the nine shipped themes (in `themes/`, installed to
`~/.config/hyprtk-bar-qt/themes/`), each shown with palette swatches:

| Theme | Character |
| --- | --- |
| `hyprtk` | Frosted glass, soft glows, clean pills |
| `hyprtk-aero` | Windows 7 Aero glass, dark, white inner glow |
| `hyprtk-clear` | Transparent bar, only module pills visible |
| `hyprtk-glass` | Transparent glass pill, bordered pills |
| `hyprtk-inverse` | Light bar inversion |
| `hyprtk-light` | Light translucent bar |
| `hyprtk-liquid-glass` | Apple liquid-glass: translucent slab, specular rim, deep shadow |
| `hyprtk-negative` | Photo-negative light bar |
| `hyprtk-reverse` | Light translucent bar |

A theme is a **waybar-style CSS pair** — `style.css` plus a `colors.css` that
imports `@import "colors.css"` from pywal's `~/.cache/wal/colors-waybar.css` and
aliases `@mauve=@color5`, `@sky=@color6`, etc. The decoder reads selectors like
`window#waybar`, `#workspaces button` (`.active`, `.occupied`, `.urgent`, `.empty`)
and the per-module pills.

Applying a theme calls `ThemeSync.apply("manual", …)` — the bar takes the theme's
colours while `accent2`/state colours keep tracking pywal.

---

## Theme import

The **Import** page adds waybar themes from anywhere on disk. The decoder
(`backend/hyprtk_bar_qt/theme_import.py`) accepts:

- a **directory** with a `style.css` (and optional `colors.css`, `config`), or
- a single `.css` file.

It resolves `@import` recursively, parses `@define-color` (with chained
`@name` references), and understands `#rgb`/`#rrggbb`/`#rrggbbaa`, `rgb()`/`rgba()`,
`alpha(base, a)`, `@name` and named `white`/`black`; `transparent`/`none` become
`None` and gradients collapse to their last resolvable token. Imported themes
**track the wallpaper** — the live pywal palette is overlaid onto the theme's
`@colorN` definitions. The font family is deliberately *not* imported, so pywal
and imported themes render identically.

It searches `~/.config/waybar`, `~/hyprtk/configs/waybar/themes`, `~/.local/share/waybar`,
`~/Downloads` and `~/Documents/GitHub` for importable themes, and `themes.py`
exposes `list` / `palette` / `installed` / `import` / `remove` to the UI.

---

## The Theme Manager panel

Toggle it from the `themer` module, the "Theme Manager" quicklink, or
`hyprtk-bar-qt-themer-toggle`. It has nine pages:

| Page | Does |
| --- | --- |
| **Wallpaper** | Folder picker + 4-column thumbnail grid; Rescan / Apply / Random |
| **Pywal** | 16-colour palette inspector, saved schemes, random wallpaper |
| **Rofi** | The active `variant.rasi` symlink + regenerated variants |
| **Bar Themes** | The nine themes above |
| **Matuwall** | A TOML editor over `matuwall.py get/set` |
| **Lock Screen** | Reads/edits the active locker's config; "Re-apply Pywal Theme" |
| **Icons** | Papirus folder colour (presets + pywal auto-match) |
| **SDDM & GRUB** | Runs the live tree's `configs/sddm/update.sh` via `pkexec` |
| **Import** | Import / list / remove waybar themes |

Backend helpers: `wallpapers.py`, `pywal.py`, `themes.py`, `theme_import.py`,
`matuwall.py`, `lock.py`, `icons.py`, `pickdir.py` — all under
`backend/hyprtk_bar_qt/`.

---

## Rofi and the lock screen

- **Rofi** — `sync-rofi-theme.sh` links `~/.config/rofi/variant.rasi` to a variant
  named from `theme.source` and `theme.theme_name` (`hyprtk-pywal` for pywal,
  otherwise `<theme_name>`), so launchers match the bar.
- **Lock screen** — `LockSync` watches `~/.cache/wal/colors.json` and re-tints the
  active locker after every wallpaper change (`data/LockSync.qml:20-33`). For
  hyprlock this is a no-op (hyprlock renders its own `hyprlock-colors.conf`); for
  the swaylock fallback it rewrites the colours in place.

---

## See also

- **[Configuration](Configuration)** — the `theme`, `animations` and `font` blocks
- **[Desktop Widgets](Desktop-Widgets)** — widgets follow the resolved theme too
- **[Settings Window](Settings-Window)** — the Themes and Fonts pages
