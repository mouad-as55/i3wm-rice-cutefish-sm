# cutefish-i3

A CutefishOS-style desktop for **Arch Linux + i3wm**: floating windows, a blurred top bar, a zooming dock, a full-screen app launcher, an iOS-style Control Center, light/dark mode, rounded notifications and a blurred lock screen.

> Unofficial fan project, not affiliated with CutefishOS. Not yet tested on a real Arch install by the author of this bundle: scripts were only syntax-checked. Please open an issue if something breaks.

![desktop](docs/screenshots/desktop-light.png)
<!-- Add your screenshots to docs/screenshots/ after installing -->

## Contents
1. [Features](#features) 2. [Requirements](#requirements) 3. [Install](#install) 4. [Shortcuts](#shortcuts) 5. [What replaces what](#what-replaces-what) 6. [Repo layout](#repo-layout) 7. [Customize](#customize) 8. [Known gaps](#known-gaps) 9. [Troubleshooting](#troubleshooting) 10. [Uninstall](#uninstall) 11. [Credits and license](#credits-and-license)

## Features
- **Dock** (Plank): bottom, hover zoom, translucent glass, launcher first, trash last, light and dark themes
- **Top bar** (Polybar): window controls (close/minimise/maximise dots), active window title, tray, Bluetooth, Wi-Fi, volume, battery, Control Center button, notifications, clock
- **Launcher** (Rofi): blurred full-screen grid with search; the dock stays visible
- **Control Center** (eww): Wi-Fi, Bluetooth, Dark Mode, Do Not Disturb, Microphone, Night Light, brightness and volume sliders, media controls, battery, settings and power buttons
- **Windows** (i3 + picom): floating by default, 12px rounded corners, soft shadows, fades, frosted glass
- **Light/dark mode** in one command: GTK, Qt, icons, bar, dock, launcher, terminal, notifications, wallpaper dimming
- **Notifications and OSD** (dunst): rounded cards top-right, volume/brightness popups with a progress bar
- **Lock screen** (betterlockscreen) and optional **login screen** (LightDM) with blurred wallpaper
- Settings hub, power menu (with confirmation), calendar popup, "disable effects" toggle, touchpad defaults

## Requirements
- Arch Linux (or an Arch-based distro) with an X11 session, `sudo`, and internet access
- An AUR helper (`yay` or `paru`) for `eww`, `betterlockscreen`, `i3lock-color`
- A GPU/driver that supports picom's `glx` backend (if blur is slow, set `backend = "xrender"` in `picom.conf`)
- picom 10 or newer (for rounded corners)

## Install
```bash
git clone https://github.com/YOUR-USERNAME/cutefish-i3.git
cd cutefish-i3
./install.sh            # add --with-dm to also set up the LightDM login screen + touchpad (uses sudo)
```
Then log out, choose the **i3** session and log in.

What `install.sh` does:
1. Installs packages from the official repos and the AUR (missing repo packages are retried through your AUR helper).
2. Clones and installs the **WhiteSur** GTK, icon, cursor and Kvantum themes from GitHub.
3. Backs up any existing config to `~/.cutefish-backup-<date>` and copies `home/` into `~`.
4. Generates a default wallpaper, applies light mode, builds the dock and caches the lock-screen image.
5. With `--with-dm`: installs the LightDM greeter config, a blurred login background and `40-touchpad.conf`.

Manual install: copy everything in `home/` into `~`, run `chmod +x ~/.config/cutefish/scripts/*.sh ~/.config/polybar/launch.sh`, replace `@HOME@` in `~/.local/share/applications/cutefish-*.desktop` with your home path, then run `~/.config/cutefish/scripts/theme.sh light` and `setup-plank.sh` from inside i3.

## Shortcuts
| Keys | Action |
|---|---|
| Super (tap) / Super+Space | Launcher |
| Ctrl+Alt+T / Super+Enter | Terminal |
| Super+E / Super+B | Files / Firefox |
| Super+, | Settings hub |
| Super+X | Control Center |
| Super+C | Calendar |
| Super+N | Show last notification |
| Alt+Tab | Window switcher |
| Super+Q / Alt+F4 | Close window |
| Super+M / Super+Shift+M | Minimise / restore |
| Super+Shift+Space | Float / tile (maximise) |
| Super+drag, Super+right-drag | Move / resize window |
| Super+R | Resize mode (arrow keys) |
| Super+1..6, Super+Shift+1..6 | Switch desk / move window to desk |
| Super+L / Ctrl+Alt+L | Lock |
| Super+Shift+Q / Ctrl+Alt+Del | Power menu |
| Super+Shift+D | Light/dark mode |
| Super+Shift+E | Effects on/off |
| Print / Super+Shift+S | Screenshot area; Shift+Print full screen |
| Super+Shift+R / C | Restart / reload i3 |

## What replaces what
| Cutefish part | Tool here | Files |
|---|---|---|
| Window manager (KWin) | i3 | `home/.config/i3/config` |
| Effects (blur, shadows, corners) | picom | `home/.config/picom/picom.conf` |
| Dock | Plank | `home/.local/share/plank/themes/*`, `scripts/setup-plank.sh` |
| Top bar / statusbar | Polybar | `home/.config/polybar/*` |
| Launcher | Rofi | `home/.config/rofi/launchpad.rasi` |
| Control Center, calendar | eww | `home/.config/eww/*` |
| Notifications, OSD | dunst | `home/.config/dunst/*`, `scripts/osd.sh` |
| Settings app | Rofi hub | `scripts/settings.sh` |
| Power menu | Rofi | `scripts/power-menu.sh` |
| Theme, icons, cursor | WhiteSur (GTK), qt5ct/qt6ct + Kvantum (Qt) | `gtk-3.0`, `gtk-4.0`, `qt5ct`, `qt6ct`, `Kvantum` |
| Terminal | kitty | `home/.config/kitty/*` |
| Files, editor, calculator | Nautilus, GNOME Text Editor, GNOME Calculator | |
| Screenshot | flameshot | i3 keybinds |
| Lock screen | betterlockscreen + xss-lock | `home/.config/betterlockscreenrc` |
| Login screen (SDDM) | LightDM + gtk-greeter | `system/lightdm/*` |
| Wallpaper + dark dimming | feh + ImageMagick | `scripts/wallpaper.sh` |
| Light/dark switch | custom | `scripts/theme.sh` |
| Meta key opens launcher | xcape | `scripts/autostart.sh` |

## Repo layout
```
install.sh  uninstall.sh  LICENSE  README.md
home/                     # copied into ~
  .xprofile  .Xresources
  .config/{i3,picom,polybar,rofi,eww,dunst,kitty,gtk-3.0,gtk-4.0,qt5ct,qt6ct,Kvantum,fontconfig}
  .config/betterlockscreenrc
  .config/cutefish/scripts/   # autostart, theme, wallpaper, osd, settings, power-menu, effects, state, setup-plank
  .local/share/{plank/themes,applications,icons/cutefish}
system/                   # copied into /etc with --with-dm
docs/screenshots/
```

## Customize
- **Accent colour** (approximation of Cutefish blue `#3A8DFF`): `polybar/colors-*.ini`, `rofi/colors-*.rasi`, `eww/colors-*.scss`, `kitty/theme-*.conf`, `dunst/themes/*.conf`
- **Dock**: edit the `dconf write` lines in `setup-plank.sh` and rerun it: `position` (left/right/bottom), `hide-mode` (`none` always show, `intelligent` smart hide, `auto` always hide), `icon-size`, `zoom-percent`, `alignment 'fill'` for the full-width dockbar; glass strength = alpha in `Cutefish-*/dock.theme`
- **Blur / corners / shadows**: `picom.conf` (`blur-strength`, `corner-radius`, `shadow-*`)
- **Wallpaper**: put images in `~/Pictures/Wallpapers` and pick one in the settings hub (Super+,) > Wallpaper; set `DIM=0` in `wallpaper.sh` to stop dimming in dark mode
- **Tiling instead of floating**: delete the `for_window [class=".*"] floating enable` line in the i3 config
- **12-hour clock**: `time = %I:%M %p` in `polybar/config.ini`
- **Animations**: install `picom-ftlabs-git` and uncomment the block at the end of `picom.conf`
- **Real Cutefish icons**: if `cutefish-icons` exists in the AUR, install it and change `ICON` in `scripts/theme.sh`

## Known gaps
i3 cannot do these, so they are approximated or missing: the global menu in the top bar, real title bars with buttons (the bar dots act on the focused window instead), the camera toggle, the Overview/Desks view, the magic-lamp minimise effect, and a notification list (only last-notification recall and Do Not Disturb). Cutefish's own apps are replaced by GTK equivalents. Colours, radii and fonts are estimates, not measured from Cutefish.

## Troubleshooting
| Problem | Fix |
|---|---|
| No rounded corners | `picom --version` must be 10+; check `picom --config ~/.config/picom/picom.conf` for errors |
| Blur missing or laggy | try `backend = "xrender"`, or lower `blur-strength` |
| Bar icons are empty boxes | install `ttf-font-awesome` (v6) and run `fc-cache -f` |
| Control Center does not open | `eww daemon`, then `eww logs`; check `eww open control-center` by hand |
| Dock missing | run `~/.config/cutefish/scripts/setup-plank.sh` inside i3 |
| Launcher rofi error about `calc` | update rofi, or replace the `height` line in `launchpad.rasi` with `height: 80%;` |
| Super tap does nothing | `xcape` must be running (`pgrep xcape`) |
| Qt apps ignore the theme | check `~/.xprofile` was sourced (`echo $QT_QPA_PLATFORMTHEME`), open `qt5ct` and `kvantummanager` |
| No battery/Wi-Fi icon | the bar only shows them when the hardware exists; see `polybar/launch.sh` |

## Uninstall
```bash
./uninstall.sh          # removes installed files and restores the newest ~/.cutefish-backup-*
```

## Credits and license
Configs in this repo: MIT (see `LICENSE`). Inspired by [CutefishOS](https://github.com/cutefishos). The installer downloads [WhiteSur](https://github.com/vinceliuice) themes, which have their own licenses. Built on i3, picom, Polybar, Plank, Rofi, eww, dunst, kitty and betterlockscreen.
