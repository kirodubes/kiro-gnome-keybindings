# Changelog

All notable changes to **kiro-gnome-keybindings** are documented here. Dates are `YYYY.MM.DD`, newest first.

## 2026.12.26

### Super + Ctrl + Shift + V: Virtual Machine Tweak Tool

- **What Changed:** Super + Ctrl + Shift + V opens the Virtual Machine Tweak Tool (Erik), next to G for the Gaming Tweak Tool, the same key on every Kiro
  desktop. With Virtual Machine Tweak Tool Premium installed it opens Premium.
- **Technical Details:** the key was free here. New users get it; existing users keep their own configuration.
- **Files Modified:** `50-kiro-gnome-keybindings`, `keybindings.txt`, `generate-keys.py`, `keybindings.txt`, `keys.list`, `CHANGELOG.md`

## 2026.12.25

### What Changed
- **The file manager, task manager and screenshot keys open GNOME's own programs.** They started Thunar, XFCE's task manager and two
  screenshot tools that a GNOME system doesn't have, so the keys did nothing. Now: Files, System Monitor and Flameshot.

### Technical Details
- `generate-keys.py`: `nautilus --new-window` (4 keys), `gnome-system-monitor`, `flameshot gui` (Ctrl+Print, Ctrl+Shift+Print). Found in a test
  install of a GNOME edition.

### Files Modified
- `generate-keys.py`, `etc/dconf/db/local.d/50-kiro-gnome-keybindings`, `keybindings.txt`, `keys.list`

## 2026.12.21

### What Changed
- **New keys now reach existing users.** Once a user changes one shortcut in Settings > Keyboard, GNOME keeps its
  own copy of the key list, and that copy hides every key added later (Super+Ctrl+Shift+G, Gaming Tweak Tool). The
  keybindings overview (Super+Ctrl+S) missed new keys too: it reads the user's `~/.config/gnome/keybindings.txt`, copied
  from skel when the user was made. A login script now adds keys that are new since the last login to both. A Kiro
  key the user removed stays removed.

### Technical Details
- `kiro-new-keys.py`, started by `/etc/xdg/autostart/kiro-gnome-new-keys.desktop`: the same code as in
  kiro-cinnamon-keybindings, with this package's dconf path and sheet path at the top.
  First run: every id up to the highest `custom-kiro-<N>` in the user's list counts as offered (a gap is a key the user
  removed); ids it has offered go to `~/.local/state/kiro-gnome-keybindings/seen`. Each line goes at the end of its own section.
- `generate-keys.py` also writes `usr/share/kiro-gnome-keybindings/keys.list` (id, section header, sheet line).
- Tested on riker with a copy of the script: a list without the last two keys plus a user key gets them back, a second run
  changes nothing, a removed key is not added back; an old sheet (before Super+Ctrl+Shift+G) and a sheet without
  every line outside section 1 both came out equal to the shipped sheet.

### Files Modified
- `generate-keys.py`, `README.md`, `CLAUDE.md`, `CHANGELOG.md`
- New: `usr/share/kiro-gnome-keybindings/kiro-new-keys.py`, `usr/share/kiro-gnome-keybindings/keys.list`,
  `etc/xdg/autostart/kiro-gnome-new-keys.desktop`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens Gaming Tweak Tool**, the same key as on every other Kiro desktop (new last entry in generate-keys.py, outputs regenerated).

### Technical Details
- One new last entry in `generate-keys.py`; generated key files and keybindings.txt regenerated.

### Files Modified
- `generate-keys.py` and its generated outputs

## 2026.12.09

### What Changed
- **alt + f / alt + t: favourite / trash wallpaper**, as on ohmychadwm (Erik). Before, alt + f and alt + t were
  left unbound for app File/Tools menus. That was Claude's own call, never Erik's, and ohmychadwm and XFCE bind both.
  Tested on the kiro-gnome VM: alt + f adds to Favorites, alt + t trashes and moves on.
- **The rest of ohmychadwm's keys where the desktop leaves them free** (Erik): super + KP_Enter terminal, super +
  shift + KP_Enter file manager, F12 terminal, ctrl + alt + q / w / comma (second keys for Alacritty Tweak Tool,
  Fastfetch Tweak Tool, Mintstick), ctrl + alt + k logout menu, super + ctrl + Print flameshot, alt + Left / Right
  previous / next wallpaper, alt + Up / Down pause / resume Variety, super + ctrl + space Variety selector, ctrl +
  Print xfce4-screenshooter, ctrl + shift + Print gnome-screenshot. Left out because the desktop uses them: super + v
  (GNOME's notification list) and super + shift + Escape (GNOME's own).
  Not taken over: the pywal (alt + shift) keys and kiro-powermenu (Erik). Checked against the desktop's own schemas
  (the running GNOME VM).
  Tested on the kiro-gnome VM: F12, super + KP_Enter, ctrl + alt + q / w / comma / k, alt + Right / Up / Down, super +
  ctrl + space, ctrl + shift + Print, super + ctrl + Print all start their app or reach Variety.

### Technical Details
- Two rows added to `generate-keys.py` after alt + n / alt + p; dconf file and both keybindings.txt regenerated.

### Files Modified
- generate-keys.py, etc/dconf/db/local.d/50-kiro-gnome-keybindings, both keybindings.txt copies

## 2026.12.06

### What Changed
- **alt + n / alt + p: next / previous wallpaper**, as on ohmychadwm, next to super + alt + n/p (Erik). alt + f and
  alt + t stay free: they open the File and Tools menus in apps.
- **ctrl + alt + t opens alacritty** (GNOME has no terminal key), and GNOME's default terminal is alacritty.
- **super + q and super + shift + q close the window** (as on the Kiro tiling window managers); alt + F4 stays.
- Initial package: the Kiro keys for GNOME. 45 custom shortcuts from the ohmychadwm master set: terminal, file
  manager, browsers, editors, tweak tools, OBS, btop, pavucontrol, wallpaper keys, lock, logout menu, key sheet. None
  collides with GNOME's own keys (checked against GNOME 51); super + F1 stays GNOME's help.

### Technical Details
- `org/gnome/desktop/applications/terminal`: exec `alacritty`, exec-arg `-e`. Close: `org/gnome/desktop/wm/keybindings
  close` = alt + F4, super + q, super + shift + q. Tested on a Belgian-layout box.
- GNOME custom shortcuts: `custom-keybindings` (paths) in `org.gnome.settings-daemon.plugins.media-keys` plus
  relocatable `custom-keybindings/<id>/` folders (`name`, `command`, `binding`). Shipped as system dconf defaults in
  `/etc/dconf/db/local.d/`; a user's own change wins. IDs `custom-kiro-NN`.
- Lock runs `loginctl lock-session`. On a test machine with SDDM, GNOME 51 did not lock with its own super + l
  either: GNOME's screen shield needs GDM.
- Checked on a Belgian-layout test machine (GNOME 51, Wayland): super + ctrl + a at the AZERTY position,
  super + Return, super + shift + f, ctrl + alt + u, ctrl + alt + v, super + k and super + alt + n work.

### Files Modified
- `etc/dconf/db/local.d/50-kiro-gnome-keybindings`, `etc/skel/.config/gnome/keybindings.txt`,
  `usr/share/kiro-gnome-keybindings/keybindings.txt`, `generate-keys.py`, README.md, CLAUDE.md, scaffold
