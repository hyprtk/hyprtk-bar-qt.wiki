# Bundling & vendoring

hyprtk-bar-qt is a self-contained app: it vendors the pieces it needs so a machine
with Quickshell/Qt6 installed needs no extra downloads.

---

## What is bundled

| Item | Path | Installed to |
| --- | --- | --- |
| pywal16 (`wal`) | `vendor/pywal16/` | `~/.local/share/hyprtk-bar-qt/vendor/pywal16` (+ a `wal` launcher in the venv, symlinked to `~/.local/bin/wal`) |
| Nerd Font | `assets/fonts/SymbolsNerdFont-Regular.ttf` | `~/.local/share/fonts/` |
| Bar themes | `themes/` | `~/.config/hyprtk-bar-qt/themes/` |
| Clock widget themes | `assets/widgets/clock/` | `~/.config/hyprtk-bar-qt/widget-themes/clock/` |
| Wallpapers | `Wallpapers/` | `~/Pictures/Wallpapers/` (no-clobber) |
| Scripts | `scripts/` | `~/.local/share/hyprtk-bar-qt/scripts/` |
| Default config | `config.json` | `~/.config/hyprtk-bar-qt/config.json` (fresh installs only) |

---

## pywal16

`vendor/pywal16/` is a verbatim copy of
[pywal16](https://github.com/eylles/pywal16) (fork `hyprtk/pywal16`, `wal 3.8.15`).
It is pure Python (stdlib only) and is run from the bar's venv via `PYTHONPATH` —
no `pip install`, no build, no network:

```sh
export PYTHONPATH="$INSTALL_DIR/vendor/pywal16${PYTHONPATH:+:$PYTHONPATH}"
exec "$INSTALL_DIR/venv/bin/python3" -m pywal "$@"
```

The venv exists **only** to run `wal`. That is why the backend needs no
third-party packages, and why `PYTHONPATH` is enough (no install step).

Do not edit the vendored tree; fixes belong in the bar, not in the upstream copy.

---

## Re-vendoring into hyprtk-merged

hyprtk-bar-qt is vendored byte-identically into the hyprtk tree (the main dev tree
`hyprtk-merged`, and from there to dotfiles/live via a promote). Vendor with:

```sh
git -C <hyprtk-bar-qt checkout> archive HEAD | tar -x -C <tree>/installer/hyprtk-bar-qt
```

(`rm -rf` the destination first so removed files do not linger.) The bar is the
source of truth; never patch a vendored copy — fix the bar repo and re-vendor.

---

## See also

- **[Installer Internals](Installer-Internals)** — where the bundle lands
- **[Development](Development)** — the repo layout
