# kiro-gnome-keybindings

The Kiro keyboard shortcuts for the **GNOME** desktop: the same keys the Kiro tiling window managers use (ohmychadwm
is the master), added where GNOME leaves them free.

## What it ships

| Path | What |
|---|---|
| `/etc/dconf/db/local.d/50-kiro-gnome-keybindings` | 46 GNOME custom shortcuts as system defaults, plus super + q / super + shift + q to close a window and
  alacritty as the default terminal |
| `/etc/skel/.config/gnome/keybindings.txt` | the key sheet for new users |
| `/usr/share/kiro-gnome-keybindings/keybindings.txt` | the same sheet, for users who already exist |
| `/etc/xdg/autostart/kiro-gnome-new-keys.desktop` + `/usr/share/kiro-gnome-keybindings/kiro-new-keys.py` | at login, adds keys that are new in an update to a user's own key list and key sheet |

Highlights: `super + Return` / `ctrl + alt + t` terminal (alacritty), `super + q` close window, `super + shift + f` file manager, `ctrl + alt + v/f/b/c/o` browsers,
`ctrl + alt + e` ArchLinux Tweak Tool, `alt + n` / `super + alt + n` next wallpaper, `super + ctrl + l` lock, `super + x` logout
menu, `super + ctrl + s` / `super + k` the key sheet. The full list is in
[keybindings.txt](usr/share/kiro-gnome-keybindings/keybindings.txt).

## How it works

GNOME reads custom shortcuts from `org.gnome.settings-daemon.plugins.media-keys custom-keybindings` and one folder
per shortcut under `/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/` (Settings > Keyboard >
Keyboard Shortcuts > Custom Shortcuts). This package sets them as **system dconf defaults**, so new and existing users
get the keys at their next login, and a shortcut a user changes or removes wins. GNOME's own keys (super, super + a,
super + l, super + s, super + 1..9, super + F1, ...) stay as they are; none of the Kiro keys needs them.

The lock key runs `loginctl lock-session`, which GNOME's screen shield answers. GNOME's lock screen needs GDM: with
another display manager neither GNOME's own super + l nor this key locks.

Once a user changes one shortcut in Settings > Keyboard, GNOME keeps its own copy of the whole list, and keys added in
a later update would not show up for that user. A small script that runs at login adds those new keys to the
user's list and to their `~/.config/gnome/keybindings.txt`. It remembers which keys it already added, so a Kiro
key you removed stays removed.

## Install

```bash
sudo pacman -S kiro-gnome-keybindings
```

ArchLinux Tweak Tool installs it with the GNOME desktop.

## Changing the keys

Edit the list in `generate-keys.py` and run `python3 generate-keys.py` from the repo root: it writes `keys.list` (for
the login script), the dconf file
and both `keybindings.txt` copies, and stops on a duplicate key.

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->
