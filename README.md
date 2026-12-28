# Umbriel — a dwm-style Wayland setup

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![wlroots](https://img.shields.io/badge/wlroots-0.20-orange.svg)
![C++](https://img.shields.io/badge/C%2B%2B-23-blue.svg)
![Wayland](https://img.shields.io/badge/Wayland-compositor-4a90d9.svg)

[Umbriel](https://docs.noctalia.dev/umbriel/) is a Wayland compositor.
[Noctalia](https://docs.noctalia.dev/noctalia/) is its shell (bar, launcher,
overview, OSD, notifications). **This repository holds the Umbriel source and
my live configs** — a dwm/X11 setup recreated on Wayland with the same muscle
memory: tags, `J`/`K` focus, `H`/`L` master, `Alt` monitor moves.

![Umbriel in the scrolling layout: a terminal centered, with the neighboring columns continuing past both edges](docs/user/assets/index-hero.webp)

> [!NOTE]
> This is a **personal fork** of [`noctalia-dev/umbriel`](https://github.com/noctalia-dev/umbriel).
> The `Configs/` tree and a handful of local source commits are mine; everything
> else is upstream. The upstream user documentation is the reference for every
> config key and feature: <https://docs.noctalia.dev/umbriel/>.

## Contents

- [What's in this repo](#whats-in-this-repo)
- [The three sibling repos](#the-three-sibling-repos)
- [Dependencies](#dependencies)
- [Build & install](#build--install)
- [Symlink the configs into `$HOME`](#symlink-the-configs-into-home)
- [Running it](#running-it)
- [Editing config (hot reload + IPC)](#editing-config-hot-reload--ipc)
- [Theming pipeline](#theming-pipeline)
- [Keybinds](#keybinds)
- [FAQ / gotchas](#faq--gotchas)
- [Updating from upstream](#updating-from-upstream)
- [License & credits](#license--credits)

## What's in this repo

```
umbriel-wm/
├── README.md                 ← this file
├── Configs/                  ← my live Umbriel config tree (symlinked into $HOME)
│   ├── .config/umbriel/      ← symlinked to ~/.config/umbriel
│   │   ├── config.toml       ← the real config: keybinds, layout, rules  (hand-edited)
│   │   ├── focus.toml        ← written at runtime by focus-follows-mouse-toggle
│   │   ├── opacity.toml      ← written at runtime by toggle-kitty-opacity-wayland
│   │   └── noctalia.toml     ← written at runtime from the active Noctalia theme
│   └── noctalia.toml         ← stray reference copy — unused
├── src/                      ← the compositor (server, input, scene, layout, output, …)
├── umbrielfx/                ← in-tree effects library: blur, shadows, rounded corners
├── protocols/                ← bundled Wayland protocol XML
├── data/                     ← session bits: start-umbriel, .desktop, systemd/dinit units
├── docs/                     ← upstream user + design documentation
├── examples/                 ← reference config.toml and GLSL effect examples
├── tests/                    ← unit tests + headless compositor harness
├── tools/                    ← doc/screenshot/build helpers
├── nix/ · flake.nix          ← Nix packaging
├── justfile                  ← task runner: configure / build / run / test / install
├── meson.build · meson_options.txt   ← Meson build definition and options
├── CONTRIBUTING.md · SCOPE.md · PACKAGING.md · MAINTAINERS.md
├── VERSION · flake.lock · lefthook.yml
├── .clang-format · .clang-tidy · .gitignore
└── build-release/            ← ⚙ active Meson build dir (gitignored; the installed binary)
```

Build directories (`build-*`) are disposable and gitignored; only
`build-release/` exists right now. A debug build is `build-debug/`, created on
demand — see [Build & install](#build--install).

A quick "what is what" for the parts that are easy to mix up:

| Path | What it actually is |
|---|---|
| `Configs/.config/umbriel/config.toml` | The only file you normally edit. Everything else in that folder is generated. |
| `Configs/.config/umbriel/{focus,opacity,noctalia}.toml` | Runtime chunks, rewritten by scripts, listed in `config.toml` under `[include.optional]`. Safe to ignore in git. |
| `Configs/noctalia.toml` | A leftover reference copy. **Not** used by the running setup. |
| `src/` | Umbriel's own source. Editing it means rebuilding. |
| `umbrielfx/` | The effects library Umbriel links against (blur/shadows/corners/animations). |
| `build-release/` | Throwaway build output for release. Holds the `umbriel` binary that gets installed. Not tracked by git. |
| `build-*` (others) | Disposable, gitignored build dirs. Types follow the `justfile`: `build-debug/`, `build-release/`, `build-asan/`, `build-tracy/`. |
| `compile_commands.json` | Symlink to `build-release/compile_commands.json`, for clangd. |

## The three sibling repos

This setup spans three checkouts under `~/Linux_Config/`:

| Repo | Path | Contains |
|---|---|---|
| **umbriel-wm** (this) | `~/Linux_Config/umbriel-wm` | Compositor **source** + Umbriel **configs** |
| **noctalia-shell** | `~/Linux_Config/noctalia-shell` | Noctalia **source** (patched, built here) + Noctalia **configs** |
| **dotfiles** | `~/Linux_Config/dotfiles` | `~/.config/scripts/*`, kitty, pywal, btop, Emacs, … |

Many keybinds call helper scripts from the **dotfiles** repo, surfaced at
`~/.config/scripts/…` (e.g. `system/layout-gaps`, `audio-video/screenrecord-wayland`,
`images-photos-wallpapers/loadouts-wayland`). If that symlink is missing, those
binds silently do nothing — see [FAQ](#faq--gotchas). The Noctalia side has its
own README in `~/Linux_Config/noctalia-shell/README.md`.

## Dependencies

Runtime (Arch / CachyOS package names):

```
umbriel noctalia            # the WM + shell (from repo packages)
wlroots0.20 libinput libxkbcommon wayland pixman cairo pango glib2
libdrm libdisplay-info lcms2 libei libxcb xcb-util-wm tomlplusplus
mesa libglvnd jemalloc xorg-xwayland xdg-desktop-portal-umbriel
```

Helper tools used by the keybinds/scripts:

```
kitty fzf grim slurp wal (python-pywal) wl-screenrec   # wl-clipboard optional
```

Optional: Doom Emacs (theming is wired into the Noctalia templates).

Build (only if building from source):

```
meson ninja gcc/clang pkg-config wayland-scanner python3 zig
```

The authoritative dependency list for every distro lives in
[`PACKAGING.md`](PACKAGING.md).

## Build & install

Skip this if you installed Umbriel from a package (`sudo pacman -S umbriel`).
To build this checkout and (re)install it:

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

> [!TIP]
> Only `build-release/` is kept around. A debug build is created on demand with
> `just debug` (it makes `build-debug/`) and can be deleted again with
> `just clean debug` — nothing depends on it.

Useful extras:

```sh
just test      # unit tests + umbrielfx suites
just run       # build and run a nested session to try changes safely
just --list    # every recipe
```

See [`docs/user/building.md`](docs/user/building.md) for library requirements,
Nix, and installing under `$HOME`.

## Symlink the configs into `$HOME`

The config trees live in the repos and are symlinked into place, dotfiles-style:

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

## Running it

Log out and pick **Umbriel** at the display-manager login screen (there is an
`umbriel.desktop` session entry), or start it from a TTY:

```sh
start-umbriel        # launches umbriel, which autostarts noctalia
```

`start-umbriel` sets up the session (DBus, env, Xwayland) and then execs the
compositor. Umbriel autostart is defined in `[general] autostart = ["noctalia"]`
in `config.toml`.

## Editing config (hot reload + IPC)

Umbriel configs are **hot-reloaded** — edit `Configs/.config/umbriel/**`, save,
and it applies live. No rebuild, no logout.

```sh
umbriel config validate    # check your edits before/after saving
```

You can also swap in a whole config file at runtime:

```sh
umbriel msg config-replace ~/Linux_Config/umbriel-wm/Configs/.config/umbriel/config.toml
```

Anything the shell does is reachable over the same IPC, which is how the
keybinds drive Noctalia (its OSDs show for volume/brightness/media):

```sh
umbriel msg workspace-switch --index 3
umbriel msg output-enable  eDP-2
umbriel msg output-disable eDP-2
```

Full command list: [`docs/user/ipc.md`](docs/user/ipc.md) and
[`docs/user/keybinds.md`](docs/user/keybinds.md).

## Theming pipeline

- **Tags** are fixed positions `1..9` on **each** monitor (like dwm's tag bar):
  every tag always exists, `Mod+N` acts on the monitor under the pointer, and
  windows stay on their tag.
- **kitty + Emacs** take their background/foreground/accent from the bar palette
  and their 16 ANSI colors from **pywal**.
- **Loadouts**: the Noctalia `wallpaper_changed` hook runs
  `loadouts-wayland --apply`, so each wallpaper applies its matching loadout
  (banner, fastfetch, keyboard, wal colors).
- **Palette source = pywal (4 backends)**: `noctalia-pywal-palette` builds a
  Noctalia custom palette per pywal backend from the current wallpaper —
  `wal` → "Pywal", `colorthief` → "Pywal Colorthief", `colorz` → "Pywal
  Colorz", `haishoku` → "Pywal Haishoku" (`~/.config/noctalia/palettes/*.json`,
  all `base = "Pywal"` so the picker groups them). The loadouts pipeline re-runs
  it on every wallpaper/theme change; each backend runs in a throwaway cache so
  the real `~/.cache/wal` is untouched. Pick one in **Settings → Appearance →
  Theme → Palette Source: Custom → "Pywal"**. It never switches the source on
  its own, so Wallpaper/Community/Built-In still work. `--enable` / `--disable`
  toggle generation + switch.
- **Emacs theme mode**: on Wayland the `emacs-apply-noctalia` post-hook follows
  the active palette — custom "Pywal" → the original pywal scheme
  (`ewal-doom-one`); anything else → the Noctalia bar theme (with pywal ANSI).
  On X11 it still always uses pywal (`my-kitty`).
- **Screenshots** go to `~/Screenshots`.

## Keybinds

`Mod` = Super/Win. This is the dwm keymap, recreated; the authoritative list
(and the dwm bind each key mirrors) is `Configs/.config/umbriel/config.toml`
under `[keybinds]`.

### Apps & session

| Key | Action |
|---|---|
| `Mod+Return` | terminal (kitty) |
| `Mod+N` / `Mod+P` | launcher |
| `Mod+B` | browser (helium) |
| `Mod+D` / `Mod+Shift+D` | Discord (concord) / Vesktop + rich presence |
| `Mod+E` | floating Emacs client |
| `Mod+Shift+F` | file browser (luciole) |
| `Mod+Q` / `Mod+Shift+Q` | close window / close all **other** windows in tag |
| `Mod+BackSpace` / `Mod+Shift+BackSpace` | lock / quit session |
| `Mod+Ctrl+X` | re-apply palette (`templates-apply`) |

### Tags / workspaces

| Key | Action |
|---|---|
| `Mod+1..9` | switch tag |
| `Mod+Shift+1..9` | move window to tag |
| `Mod+Ctrl+1..9` | swap tags (dwm `toggleview`) |
| `Mod+Ctrl+Shift+1..9` | move window silently (dwm `toggletag`) |
| `Mod+0` / `Mod+Tab` | spread overview / previous tag |

### Focus, resize & monitors

| Key | Action |
|---|---|
| `Mod+J` / `Mod+K` | focus next / previous (dwm `stackkeys`) |
| `Mod+Shift+J` / `Mod+Shift+K` | swap next / previous (dwm `pushstack`) |
| `Mod+H` / `Mod+L` | master area smaller / larger |
| `Mod+←↓↑→` | directional focus |
| `Mod+Shift+←→↑↓` | resize edges |
| `Mod+Ctrl+←→↑↓` | resize opposite edges |
| `Mod+R` | cycle window width |
| `Mod+Shift+I` / `Mod+Ctrl+I` | master count + / − |
| `Alt+H` / `Alt+L` | move window to previous / next monitor |
| `Alt+J` / `Alt+K` | focus next / previous monitor |
| `Mod+Ctrl+WheelUp` / `WheelDown` | zoom in / out |

### Window state & layout

| Key | Action |
|---|---|
| `Mod+F` | fullscreen |
| `Mod+T` / `Mod+Shift+Space` | toggle floating |
| `Mod+M` | maximize to edges |
| `Mod+W` | tab-group the column |
| `Mod+Ctrl+Shift+P` | pin / sticky (follows active tag) |
| `Mod+KP_0` | toggle layout (scrolling ↔ master) |
| `Mod+O` / `Mod+Space` | overview / scratchpad |
| `Mod+Alt+Shift+Space` / `Mod+Alt+Ctrl+Space` | send to scratchpad / restore |
| `Mod+Ctrl+B` | toggle the bar |

### Screens & shortcuts

| Key | Action |
|---|---|
| `Mod+Shift+S` / `Mod+F2` | screenshot (fullscreen) |
| `Mod+Ctrl+S` | screenshot region |
| `Mod+Shift+R` | toggle screen recording |
| `Mod+Shift+T` | toggle trackpad |
| `Mod+Alt+T` | toggle kitty opacity |
| `Mod+Shift+W` | loadouts (wallpaper) picker |
| `Mod+G` / `Mod+Shift+G` | decrease / increase gaps |
| `Mod+Ctrl+Shift+F` | toggle focus-follows-mouse |

Media keys (volume, mic, brightness, media, mail) are routed through Noctalia so
its OSDs show; they carry `allow_when_locked = true`.

## FAQ / gotchas

**Where did `build-dwm/` go, and how do I get a debug build back?**
`build-dwm/` was a stale Meson **debug** build directory under a confusing name.
Nothing — not the `justfile`, not any script, not the docs — referenced it, so it
was removed. The **active** build directory is `build-release/` (its binary is
the one installed as `/usr/local/bin/umbriel`). To recreate a debug build:

```sh
just debug        # creates build-debug/
just run          # build + launch a nested session to try it
just clean debug  # delete it again when you're done
```

**My config edits don't apply.**
Run `umbriel config validate`. Also make sure the file you edited is one of the
files listed under `[include.optional]` (or `[include] files`) in
`config.toml` — a `.toml` sitting in `~/.config/umbriel/` is ignored until it is
included.

**A keybind does nothing (scripts, screenshots, gaps, …).**
Most binds `spawn` a helper under `~/.config/scripts/`. That path must be a
symlink into the **dotfiles** repo:

```sh
ln -sfn ~/Linux_Config/dotfiles/scripts/.config/scripts ~/.config/scripts
```

**Where does the shell/border color come from?**
Both `~/.config/umbriel/opacity.toml` and `~/.config/umbriel/noctalia.toml` are
generated at runtime (kitty opacity toggle, and the Noctalia theme). Don't
hand-edit them; edit the theme or use the keybinds.

**Is `Configs/noctalia.toml` used?**
No. It is a stray reference copy kept for comparison. The live Noctalia configs
come from the `noctalia-shell` repo (see the symlink table).

**How do I try a change without logging out?**
`just run` builds and launches a nested Umbriel session inside your current one.

## Updating from upstream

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

## License & credits

MIT — see [`LICENSE`](LICENSE). Umbriel is developed upstream by the
[Noctalia team](https://github.com/noctalia-dev); this repo is a personal fork.
Noctalia lives in [`~/Linux_Config/noctalia-shell`](../noctalia-shell).
