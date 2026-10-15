# Notifications

hyprtk-bar-qt ships its **own notification daemon** — it owns the
`org.freedesktop.Notifications` bus name, so you do **not** need a separate
daemon (dunst, mako, swaync, …). It is implemented entirely in QML via
`Quickshell.Services.Notifications` (`data/NotifyData.qml`); there is no Python
notifications backend.

---

## Enable / disable

Notifications are **on by default**. Two independent opt-outs:

- the environment variable `HYPRTK_BAR_QT_NOTIFICATIONS=0`, or
- `notifications.enabled = false` in the config.

```sh
HYPRTK_BAR_QT_NOTIFICATIONS=0 hyprtk-bar-qt
```

When the daemon is enabled, `NotifyData` first **kills any competing daemon**
(`dunst`, `mako`, `swaync`, `xfce4-notifyd`) before registering, so only one
process can hold the bus name (`data/NotifyData.qml:36-49`).

---

## Toasts

Transient toasts are rendered by `surface/Notifications.qml` on the focused
monitor, under/over the bar according to `position`. Each toast shows the app
icon, app name, summary, body, an optional image and any action buttons.

- The stack is capped at **three** toasts; duplicates are filtered.
- Each toast auto-dismisses after the notification's own `expireTimeout`
  (clamped to ≥ 1500 ms) or, failing that, `notifications.default_timeout`.
- The `×` dismisses immediately.

---

## Notification centre

The `notifications` (bell) module shows a bell with a **red unread badge**
(capped at `9+`). Clicking it toggles the centre and marks everything read
(`UiState.notificationCenterOpen` + `NotifyData.markRead()`).

`surface/NotificationCenter.qml` is a Win11-style history panel (`IPC` target
`notifications`):

| Feature | Detail |
| --- | --- |
| History | Newest-first, capped at `notifications.max_stored` |
| Per item | App icon, app name, relative age (`ago()`), summary, body, image, action chips |
| Remove | The `×` dismisses and removes one entry |
| Clear all | Empties the history |
| States | "No notifications" when empty; a warning when the daemon is disabled |

Config: `notifications.{enabled,max_stored,default_timeout}`.

---

## Under the hood

- **Unread count** is incremented on every notification and cleared by
  `markRead()` (called when the centre opens and when the bell is clicked).
- **History** keeps tracked notifications in arrival order, pruned to
  `max_stored`; a timestamp map powers the relative ages.
- **Toasts** are pushed onto a short-lived list and dropped on dismissal or
  timeout.

Because the daemon is QML-only, it lives and dies with the bar. If you prefer a
standalone daemon, launch with `HYPRTK_BAR_QT_NOTIFICATIONS=0` and run yours.

---

## See also

- **[Configuration](Configuration)** — the `notifications` block
- **[Panels](Panels)** — the quick-settings and other flyouts
