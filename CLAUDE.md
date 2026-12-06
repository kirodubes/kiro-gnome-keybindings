# CLAUDE.md — kiro-gnome-keybindings

The Kiro keys for GNOME (GNOME 51 is Wayland-only; XDG_CURRENT_DESKTOP=GNOME). User-facing description:
[README.md](./README.md). Sibling of kiro-budgie-, kiro-mate-, kiro-cinnamon- and kiro-plasma-keybindings.

## How it works
- `org.gnome.settings-daemon.plugins.media-keys custom-keybindings` (paths) +
  `/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/<id>/` (`name`, `command`, `binding`).
  System dconf defaults in `/etc/dconf/db/local.d/50-kiro-gnome-keybindings`.

## Do not change
- **Edit `generate-keys.py`, never the generated files**; then `ruff check generate-keys.py`.
- **Only keys GNOME leaves free.** GNOME's own: super (overview), super + a/l/s/v/m/h/n/o/p, super + 1..9 and
  super + ctrl + 1..9, super + arrows/Home/End/PgUp/PgDn, super + space, super + F1, ctrl + alt + F1..F12 (console
  switch), ctrl + alt + Delete/Tab/Escape/arrows, alt + F2/F4..F10. Check with `gsettings list-recursively` on the
  GNOME schemas before adding a key.
- GNOME lock needs GDM; with SDDM nothing locks (GNOME's own super + l neither). Not this package's bug.
- Testing on the test box: don't press ctrl + alt + e (ATT asks the admin password through polkit; closing it counts
  as a failed login and locks that account for 10 minutes).

## Build
Recipe `~/KIRO-PKG-BUILD-APPS/kiro-gnome-keybindings`, flow `flow-kiro-gnome-keybindings`, nemesis_repo.
Erik runs it.
