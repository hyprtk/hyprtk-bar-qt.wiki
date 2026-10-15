# System Tray

The `tray` module (`bar/modules/Tray.qml`) shows **StatusNotifier (SNI)** items —
the Wayland-standard tray protocol — for apps like NetworkManager, Bluetooth,
volume applets and chat clients. It is backed by Quickshell's
`SystemTray` service.

---

## Icons

Rather than scaling each app's pixmap, the tray renders a **Nerd Font glyph**
chosen by heuristics over the item's `id` + `icon` + `title`
(`bar/modules/Tray.qml:25-57`): wifi, ethernet, bluetooth, volume, battery,
printer, clipboard, mail, music, chat, keyboard, screenshot and a generic dot.
An item that looks disabled/inactive is drawn in the dim colour, otherwise the
foreground colour.

This keeps every tray entry visually consistent with the rest of the bar (and
avoids blurry upscaled pixmaps).

---

## Menus

Items that export a menu get a **native `com.canonical.dbusmenu` menu**, opened on
right-click via a `QsMenuAnchor` anchored to the bar window
(`bar/modules/Tray.qml:100-108`). This is the same menu protocol the apps expose
to any panel, so applets (nm-applet, blueman, …) look and behave as expected.

---

## Clicking

| Button | Action |
| --- | --- |
| Left | `activate()` — or, for **nm-applet**, launch `nm-connection-editor` |
| Middle | `secondaryActivate()` |
| Right | Open the DBusMenu (if the item has one) |

Hover shows a tooltip with the item's title.

> **nm-applet** is special-cased: left-click always opens
> `nm-connection-editor` (the applet's own menu is not useful for connecting).
> The config's `tray.reset_nm_applet` flag is a parity placeholder and is not
> read by the code.

---

## Config

| Key | Default | Meaning |
| --- | --- | --- |
| `tray.enabled` | `true` | Show the tray |
| `tray.icon_size` | `20` | Item glyph size |
| `tray.reset_nm_applet` | `true` | Parity flag (see note above) |

---

## See also

- **[Configuration](Configuration)** — the `tray` block
- **[Modules](Modules)** — placing the tray in the layout
