# Changelog

All notable changes to **kiro-gnome-keybindings** are documented here. Dates are `YYYY.MM.DD`, newest first.

## 2026.12.09

### What Changed
- **alt + f / alt + t: favourite / trash wallpaper**, as on ohmychadwm (Erik). Before, alt + f and alt + t were
  left unbound for app File/Tools menus. That was Claude's own call, never Erik's, and ohmychadwm and XFCE bind both.
  Tested on the kiro-gnome VM: alt + f adds to Favorites, alt + t trashes and moves on.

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
