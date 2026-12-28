# Umbriel — a dwm-style Wayland compositor 
![my build](umbriel1.png) ![my build2](umbriel2.png)

[Umbriel](https://docs.noctalia.dev/umbriel/) is a Wayland compositor.
[Noctalia](https://docs.noctalia.dev/noctalia/) is its shell (bar, launcher,
overview, OSD, notifications). **This repository holds the Umbriel source and my
live configs** — my dwm/X11 setup recreated on Wayland with the same muscle
memory: tags, `J`/`K` focus, `H`/`L` master, `Alt` monitor moves.

It is a **personal fork** of [`noctalia-dev/umbriel`](https://github.com/noctalia-dev/umbriel).
The `Configs/` tree and a handful of local source commits are mine; everything
else is upstream. The upstream user documentation is the reference for every
config key and feature: <https://docs.noctalia.dev/umbriel/>.

This build is controlled primarily through
`Configs/.config/umbriel/config.toml`, which is **hot-reloaded** — save the file
and it applies live, no rebuild and no logout.

---

## Overview

This build recreates my dwm keymap and workflow on Wayland. It extends Umbriel
with:

- dwm **tag semantics** — nine fixed workspaces on **each** monitor
- dwm **keymap** — `J`/`K` focus, `H`/`L` master, stack push, `Alt` monitor moves
- Master / scrolling / dwindle / stacking **layouts**
- Multi-monitor support with fixed tag positions per output
- Sticky (pinned) windows
- Scratchpads
- Tab groups
- Overview and spread-overview
- Gaps control
- pywal-driven dynamic colours (four backends)
- Noctalia shell statusbar and OSDs
- Automatic application rules and custom application keybinds
- Screenshot and screen-recording utilities
- Trackpad, kitty-opacity, and focus-follows-mouse toggles
- Integrated media/brightness keys routed through Noctalia
- Custom startup / session autostart
- Window and layer rules for blur, floating dialogs, and overlays

---

# Getting Started

## Mod Key

`Mod` refers to the **Super/Windows key**.

Umbriel is primarily operated through keyboard shortcuts. The most important controls are:

| Keybind                | Action                        |
| ---------------------- | ----------------------------- |
| `Mod + Enter`          | Open kitty                    |
| `Mod + N` / `Mod + P`  | Open the Noctalia launcher    |
| `Mod + Q`              | Close focused window          |
| `Mod + J / K`          | Navigate the window stack     |
| `Mod + 1-9`            | Switch tag                    |
| `Mod + Shift + J / K`  | Push focused window in stack  |
| `Mod + Shift + Space`  | Toggle floating               |
| `Mod + F`              | Toggle fullscreen             |
| `Mod + KP_0`           | Toggle layout (scrolling ↔ master) |
| `Mod + 0`              | Overview spread               |
| `Mod + Shift + BackSpace` | Quit session               |

---

# Window Management

Umbriel arranges windows according to the active layout.

The default configuration uses a master/stack arrangement with:

- `50%` master width fraction
- new windows open on top and become master
- master area on the left
- `0` window border width (no borders)

### Master Area

| Keybind                | Action                          |
| ---------------------- | ------------------------------- |
| `Mod + H`              | Decrease master area            |
| `Mod + L`              | Increase master area            |
| `Mod + Shift + I`      | Increase master window count    |
| `Mod + Ctrl + I`       | Decrease master window count    |
| `Mod + R`              | Cycle window width preset       |

### Focus & Movement

| Keybind                | Action                          |
| ---------------------- | ------------------------------- |
| `Mod + J`              | Focus next window (dwm `stackkeys +`) |
| `Mod + K`              | Focus previous window (dwm `stackkeys -`) |
| `Mod + Shift + J`      | Swap with next window (dwm `pushstack +`) |
| `Mod + Shift + K`      | Swap with previous window (dwm `pushstack -`) |
| `Mod + Left / Down / Up / Right` | Directional focus     |

### Floating Window Resize

| Keybind                 | Action                   |
| ----------------------- | ------------------------ |
| `Mod + Ctrl + Right`    | Grow right edge          |
| `Mod + Ctrl + Left`     | Shrink right edge        |
| `Mod + Ctrl + Down`     | Grow bottom edge         |
| `Mod + Ctrl + Up`       | Shrink bottom edge       |
| `Mod + Shift + Left`    | Expand left edge         |
| `Mod + Shift + Right`   | Shrink left edge         |
| `Mod + Shift + Up`      | Expand top edge          |
| `Mod + Shift + Down`    | Shrink top edge          |

### Window State

| Keybind                  | Action               |
| ------------------------ | -------------------- |
| `Mod + F`                | Toggle fullscreen    |
| `Mod + T`                | Toggle floating      |
| `Mod + Shift + Space`    | Toggle floating      |
| `Mod + M`                | Maximize to edges    |
| `Mod + W`                | Tab-group the column |
| `Mod + Ctrl + Shift + P` | Pin / sticky window  |
| `Mod + Ctrl + Shift + F` | Toggle focus-follows-mouse |

### Zoom

| Keybind                       | Action        |
| ----------------------------- | ------------- |
| `Mod + Ctrl + WheelUp`        | Zoom in       |
| `Mod + Ctrl + WheelDown`      | Zoom out      |

---

# Tags

This configuration provides nine fixed tags **on each monitor**, like dwm's tag
bar. Every tag always exists (even empty), so `Mod + N` acts on the monitor under
the pointer instead of jumping to the other screen.

| Keybind                    | Action                          |
| -------------------------- | ------------------------------- |
| `Mod + 1-9`                | View tag                        |
| `Mod + Shift + 1-9`        | Move focused window to tag      |
| `Mod + Ctrl + 1-9`         | Swap this tag's windows with tag (dwm `toggleview`) |
| `Mod + Ctrl + Shift + 1-9` | Move window without following (dwm `toggletag`) |
| `Mod + 0`                  | Overview spread                 |
| `Mod + Tab`                | Switch to previously viewed tag |

---

# Gaps

The gap between windows is configured in `config.toml`:

```toml
[layout]
gap = 12
```

It can also be adjusted live with the `layout-gaps` helper script:

| Keybind           | Action               |
| ----------------- | -------------------- |
| `Mod + G`         | Decrease gaps        |
| `Mod + Shift + G` | Increase gaps        |

---

# Multi-Monitor

| Keybind               | Action                          |
| --------------------- | ------------------------------- |
| `Alt + H`             | Move window to previous monitor |
| `Alt + L`             | Move window to next monitor     |
| `Alt + J`             | Focus next monitor              |
| `Alt + K`             | Focus previous monitor          |

Lid open/close automatically enables/disables the laptop panel (`eDP-2`) through
the `[events]` hooks in `config.toml`.

---

# Layouts

The build contains the following layouts (`[layout] mode = "master"` by default):

| Layout    | Function                        |
| --------- | ------------------------------- |
| Master    | Master/stack tiling             |
| Scrolling | Scrollable column layout        |
| Dwindle   | Dwindle tiling                  |
| Stacking  | Stacking layout                 |

`Mod + KP_0` toggles between the base layout and scrolling.

---

# Applications

| Keybind                  | Application / Function      |
| ------------------------ | --------------------------- |
| `Mod + Return`           | kitty                       |
| `Mod + N` / `Mod + P`    | Noctalia launcher           |
| `Mod + B`                | Helium browser              |
| `Mod + D`                | Discord (concord, in kitty) |
| `Mod + Shift + D`        | Vesktop + rich presence     |
| `Mod + E`                | Floating Emacs client       |
| `Mod + Shift + F`        | Luciole file browser        |
| `Mod + C`                | Camera preview              |
| `Mod + Shift + W`        | Wallpaper / loadouts picker |
| `Mod + Ctrl + X`         | Re-apply palette            |
| `Mod + Shift + R`        | Toggle screen recording     |
| `Mod + Shift + T`        | Toggle trackpad             |
| `Mod + Alt + T`          | Toggle kitty opacity        |
| `Mod + Q`                | Close focused window        |
| `Mod + Shift + Q`        | Close all other windows in tag |

---

# Audio & Input

Media keys are routed through Noctalia so its OSDs show, and they work while the
session is locked.

| Keybind                    | Action                 |
| -------------------------- | ---------------------- |
| `Volume Up`                | Increase volume        |
| `Volume Down`              | Decrease volume        |
| `Volume Mute`              | Toggle output mute     |
| `Mic Mute`                 | Toggle microphone mute |
| `Play` / `Next` / `Previous` | Media control        |

---

# Screenshots & Recording

| Keybind           | Action                  |
| ----------------- | ----------------------- |
| `Mod + Shift + S` | Full screenshot         |
| `Mod + F2`        | Full screenshot         |
| `Mod + Ctrl + S`  | Region screenshot       |
| `Mod + Shift + R` | Toggle screen recording |

Screenshots are saved to `~/Screenshots`.

---

# Brightness

| Key               | Action                    |
| ----------------- | ------------------------- |
| `Brightness Up`   | Increase brightness       |
| `Brightness Down` | Decrease brightness       |

---

# Statusbar

The shell statusbar is provided by **Noctalia**.

| Keybind          | Action              |
| ---------------- | ------------------- |
| `Mod + Ctrl + B` | Toggle the bar      |

The colour scheme follows the active Noctalia theme, driven by the pywal
pipeline (see [Appearance & Theming](#appearance--theming)).

---

# Gmail

| Keybind    | Action     |
| ---------- | ---------- |
| `Mail`     | Open Gmail |
| `Mod + F9` | Open Gmail |

---

# Overview & Pointer

| Keybind                  | Action                              |
| ------------------------ | ----------------------------------- |
| `Mod + O`                | Toggle overview                     |
| `Mod + 0`                | Overview spread                     |
| `Top-left hot corner`    | Open overview after 500 ms          |
| `Mod + Ctrl + Shift + F` | Toggle focus-follows-mouse          |
| `Mod + Space`            | Toggle scratchpad                   |
| `Mod + Alt + Shift + Space` | Send window to scratchpad         |
| `Mod + Alt + Ctrl + Space` | Restore window from scratchpad    |

---

# System Controls

| Keybind                   | Action              |
| ------------------------- | ------------------- |
| `Mod + BackSpace`         | Lock screen         |
| `Mod + Shift + BackSpace` | Quit session        |

---

# Startup

Umbriel autostart is defined in `config.toml`:

```toml
[general]
autostart = ["noctalia"]
```

The session step-up lives in `data/start-umbriel.in` — it prepares DBus, the
environment, and Xwayland, then execs the compositor. Noctalia then brings up the
bar, notifications, OSDs, and the wallpaper/loadouts pipeline.

XWayland is enabled by default, with native resolution for sharp X11 apps and a
fixed primary output (`eDP-2`) for X11 games.

---

# Window Rules

Applications can be assigned specific behaviour through `[[window_rule]]` (and
`[[layer_rule]]` for shell surfaces) in `config.toml`. See
[`docs/user/window-rules.md`](docs/user/window-rules.md).

Rules can control properties such as:

- Floating state and default size
- Monitor / output assignment
- Sticky / pinned state
- Focus behaviour
- Fullscreen and maximize behaviour
- Border width, corner radius, shadow
- Blur (including blurring over the cached wallpaper blur)
- Scratchpad assignment
- Capture exclusion (`block_capture`)

This build ships rules for Noctalia panels, the share picker, the shortcuts
window, picture-in-picture windows, and notification toasts, plus layer rules
that blur Noctalia panels, the dock, and the OSD.

---

# Appearance & Theming

- **Tags** are fixed positions `1..9` on **each** monitor (dwm's tag bar).
- **kitty + Emacs** take their background/foreground/accent from the bar palette
  and their 16 ANSI colours from **pywal**.
- **Loadouts**: the Noctalia `wallpaper_changed` hook runs
  `loadouts-wayland --apply`, so each wallpaper applies its matching loadout
  (banner, fastfetch, keyboard, wal colours).
- **Palette source = pywal (4 backends)**: `noctalia-pywal-palette` builds a
  Noctalia custom palette per pywal backend — `wal` → "Pywal", `colorthief` →
  "Pywal Colorthief", `colorz` → "Pywal Colorz", `haishoku` → "Pywal Haishoku".
  Pick one in **Settings → Appearance → Theme → Palette Source: Custom**.
- **Emacs theme mode**: on Wayland `emacs-apply-noctalia` follows the active
  palette; on X11 it always uses pywal.
- **Blur** uses a small radius (`[appearance.blur] radius = 3`), and the
  compositor ships an in-tree effects library (`umbrielfx/`) for blur, shadows,
  and rounded corners.

---

# Configuration

Umbriel is configured through `Configs/.config/umbriel/config.toml`.

The configuration contains:

- General / autostart / XWayland
- Outputs and per-monitor tag counts
- Appearance and blur
- Input, keyboard, and touchpad settings
- Keybinds
- Layout modes
- Window rules and layer rules
- Overview and hot corners
- Events (lid open/close)

Configs are **hot-reloaded**. Validate edits before or after saving:

```sh
umbriel config validate
```

You can also swap in a whole config file at runtime:

```sh
umbriel msg config-replace ~/Linux_Config/umbriel-wm/Configs/.config/umbriel/config.toml
```

Anything the shell does is reachable over the same IPC, which is how the keybinds
drive Noctalia (its OSDs show for volume/brightness/media):

```sh
umbriel msg workspace-switch --index 3
umbriel msg output-enable  eDP-2
umbriel msg output-disable eDP-2
```

Full command list: [`docs/user/ipc.md`](docs/user/ipc.md) and
[`docs/user/keybinds.md`](docs/user/keybinds.md).

---

# Quick Reference

| Keybind                    | Action                       |
| -------------------------- | ---------------------------- |
| `Mod + Enter`              | Terminal (kitty)             |
| `Mod + N` / `Mod + P`      | Launcher                     |
| `Mod + Q`                  | Close focused window         |
| `Mod + Shift + Q`          | Close all other windows in tag |
| `Mod + J / K`              | Navigate windows             |
| `Mod + Shift + J / K`      | Move windows in stack        |
| `Mod + ←↓↑→`               | Directional focus            |
| `Mod + Tab`                | Previous tag view            |
| `Mod + 1-9`                | Switch tag                   |
| `Mod + Shift + 1-9`        | Move window to tag           |
| `Mod + Ctrl + 1-9`         | Swap tags                    |
| `Mod + Ctrl + Shift + 1-9` | Move window silently         |
| `Mod + 0`                  | Overview spread              |
| `Mod + H / L`              | Master area size             |
| `Mod + Shift + I`          | Increase master count        |
| `Mod + Ctrl + I`           | Decrease master count        |
| `Mod + R`                  | Cycle width                  |
| `Mod + T` / `Mod + Shift + Space` | Toggle floating       |
| `Mod + F`                  | Fullscreen                   |
| `Mod + M`                  | Maximize to edges            |
| `Mod + W`                  | Tab group                    |
| `Mod + Ctrl + Shift + P`   | Pin / sticky window          |
| `Mod + KP_0`               | Toggle layout                |
| `Mod + O`                  | Overview                     |
| `Mod + Space`              | Scratchpad                   |
| `Mod + G`                  | Decrease gaps                |
| `Mod + Shift + G`          | Increase gaps                |
| `Alt + H / L`              | Move window between monitors |
| `Alt + J / K`              | Change monitor focus         |
| `Mod + Ctrl + B`           | Toggle bar                   |
| `Mod + Ctrl + X`           | Re-apply palette             |
| `Mod + BackSpace`          | Lock screen                  |
| `Mod + Shift + BackSpace`  | Quit session                 |

---

# Build & Install

Skip this section if you installed Umbriel from a package
(`sudo pacman -S umbriel`). To build this checkout and (re)install it:

```sh
# Configure once (release, system-wide prefix). Re-run with --reconfigure
# after changing build options.
just configure release /usr/local

# Build (this is the slow part).
just release

# Install the freshly built binary over the current one.
sudo meson install -C build-release --no-rebuild
```

The release binary lands at `build-release/umbriel`; installing it puts
`umbriel` in `/usr/local/bin`.

Useful extras:

```sh
just test      # unit tests + umbrielfx suites
just run       # build and run a nested session to try changes safely
just debug     # build a debug binary into build-debug/
just --list    # every recipe
```

Build directories (`build-*`) are disposable and gitignored; only
`build-release/` is kept around. A debug build is created on demand with
`just debug` and removed again with `just clean debug`.

To install under your home directory instead of system-wide:

```sh
just configure release "$HOME/.local"
just release
just install
```

See [`docs/user/building.md`](docs/user/building.md) for library requirements,
Nix (`nix build`), and user-local installation details.

---

# External Files

The config trees live in the repos and are symlinked into `$HOME`,
dotfiles-style:

| Symlink | Points at |
|---|---|
| `~/.config/umbriel` | `~/Linux_Config/umbriel-wm/Configs/.config/umbriel` |
| `~/.config/noctalia` | `~/Linux_Config/noctalia-shell/Configs/.config/noctalia` |
| `~/.local/state/noctalia/settings.toml` | `~/Linux_Config/noctalia-shell/Configs/.local/state/noctalia/settings.toml` |

To (re)create them:

```sh
ln -sfn "$HOME/Linux_Config/umbriel-wm/Configs/.config/umbriel" "$HOME/.config/umbriel"
ln -sfn "$HOME/Linux_Config/noctalia-shell/Configs/.config/noctalia" "$HOME/.config/noctalia"
ln -sfn "$HOME/Linux_Config/noctalia-shell/Configs/.local/state/noctalia/settings.toml" \
        "$HOME/.local/state/noctalia/settings.toml"
```

Many keybinds `spawn` a helper under `~/.config/scripts/`. That path must be a
symlink into the **dotfiles** repo, or those binds silently do nothing:

```sh
ln -sfn ~/Linux_Config/dotfiles/scripts/.config/scripts ~/.config/scripts
```

## The three sibling repos

This setup spans three checkouts under `~/Linux_Config/`:

| Repo | Path | Contains |
|---|---|---|
| **umbriel-wm** (this) | `~/Linux_Config/umbriel-wm` | Compositor **source** + Umbriel **configs** |
| **noctalia-shell** | `~/Linux_Config/noctalia-shell` | Noctalia **source** (patched, built here) + Noctalia **configs** |
| **dotfiles** | `~/Linux_Config/dotfiles` | `~/.config/scripts/*`, kitty, pywal, btop, Emacs, … |

---

# Dependencies

## Build-time (to compile Umbriel)

```
meson ninja gcc/clang pkg-config wayland-scanner python3 zig   # + a C++23 compiler
```

Development packages: `wlroots0.20`, `libinput`, `libxkbcommon`, `wayland`,
`pixman`, `cairo`, `pango`, `glib2`, `libdrm`, `libdisplay-info`, `lcms2`,
`libei`, `libxcb`, `xcb-util-wm`, `tomlplusplus`, `mesa`, `libglvnd`,
`jemalloc`.

`libxkbcommon 1.10.0` or newer is required. X11 window shapes need `xcb-shape`.

## Runtime packages (Arch / CachyOS names)

```
umbriel noctalia
wlroots0.20 libinput libxkbcommon wayland pixman cairo pango glib2
libdrm libdisplay-info lcms2 libei libxcb xcb-util-wm tomlplusplus
mesa libglvnd jemalloc xorg-xwayland xdg-desktop-portal-umbriel
```

## Helper tools used by the keybinds/scripts

```
kitty fzf grim slurp wal (python-pywal) wl-screenrec   # wl-clipboard optional
```

## Companion programs

- `kitty` — default terminal
- Noctalia — bar, launcher, overview, OSD, notifications
- `helium-browser` — browser (and the Gmail bind)
- `concord` (Discord client), `vesktop`
- `luciole` — file browser
- `emacs` + `emacsclient`
- `mpd` + `mpd-discord-rpc` — rich presence
- `xdg-desktop-portal-umbriel` — portals

The authoritative dependency list for every distro lives in
[`PACKAGING.md`](PACKAGING.md).

---

# Updating from upstream

`src/`, `docs/`, `tests/`, `protocols/`, `umbrielfx/`, and the build files track
upstream [`noctalia-dev/umbriel`](https://github.com/noctalia-dev/umbriel).
`Configs/` and a few local commits (input / multi-monitor tweaks) are
intentionally local. `origin` is the **personal fork**
(`github.com/xAtegox/Umbriel`), so point a second remote at upstream and rebase:

```sh
git remote add upstream https://github.com/noctalia-dev/umbriel.git   # once
git fetch upstream
git rebase upstream/main
# then rebuild + reinstall:
just release && sudo meson install -C build-release --no-rebuild
```

If a rebase fights the local patches, the changed files are the ones in the
local commits (`git log upstream/main..HEAD --stat`).

---

# License & Credits

MIT — see [`LICENSE`](LICENSE). Umbriel is developed upstream by the
[Noctalia team](https://github.com/noctalia-dev); this repo is a personal fork.
Noctalia lives in [`~/Linux_Config/noctalia-shell`](../noctalia-shell).
