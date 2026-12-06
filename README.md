# Obsidian Veil extras

Optional tools for the [Obsidian Veil](https://github.com/ramaanindyaa/omarchy-obsidian-veil-theme) Omarchy theme. They were split out of the theme repository because an Omarchy theme may not ship scripts or hooks. The theme works without them; these add what `omarchy theme install` cannot ship.

[Bahasa Indonesia](README.id.md)

## Install

### Option 1 — theme + extras

```bash
omarchy theme install https://github.com/ramaanindyaa/omarchy-obsidian-veil-theme
git clone https://github.com/ramaanindyaa/obsidian-veil-extras.git ~/obsidian-veil-extras
~/obsidian-veil-extras/scripts/enable-extras.sh --all
```

The first command installs and applies the core theme (colours, bar, menus, notifications, terminal, VS Code, wallpapers). `enable-extras.sh` runs once per machine and adds what `omarchy theme install` cannot ship:

| Option | What it does |
| --- | --- |
| `--hook` | Official Omarchy `theme-set` hook: 1 px borders, 5 px corners, 120–180 ms animations, solid terminals and Files, IBM Plex Sans menu font. Removes the retired graphite folder icons (Omarchy 4.6 uses Adwaita for every theme) |
| `--wallpapers` | Downloads Pilulae, Discus and Cubus (Resend) into `~/.config/omarchy/backgrounds/obsidian-veil/` |
| `--typography` | VS Code and foot fonts (see below), with a backup |
| `--all` | All of the above (default) |

Why the second step? For safety, Omarchy strips every `*.lua` file from themes installed with git. The Hyprland decoration therefore lives in `extras/hyprland-extras.lua`, and the hook appends it to the active theme's `hyprland.lua` each time Obsidian Veil is applied. When you switch to another theme, that file is regenerated and the decoration goes away with it. Keep this clone: the hook reads `extras/hyprland-extras.lua` from it. Update the extras with `git -C ~/obsidian-veil-extras pull`, and the theme with `omarchy theme update`.

### Option 2 — one command, with backup and automatic rollback

```bash
git clone https://github.com/ramaanindyaa/obsidian-veil-extras.git ~/obsidian-veil-extras
~/obsidian-veil-extras/scripts/install.sh            # add --dry-run to see the plan first
```

`install.sh`:
1. Records the current theme, wallpaper and VS Code settings in `~/.local/state/obsidian-veil/`.
2. Installs the hook.
3. Runs `omarchy theme install`.
4. Runs `enable-extras.sh --wallpapers --typography`.
5. Sets Black Ribbons as the starting wallpaper.
6. Checks `hyprctl configerrors` and rolls back automatically if new errors appear.

Options: `--local <dir>` (clone the theme from a local working copy), `--url <git-url>`, `--no-extras`.

### Wallpapers follow the theme

Once the hook is installed (`--hook`, once per machine), wallpapers come and go with the theme:

| Wallpapers | On `omarchy theme install` / `theme set obsidian-veil` | On `omarchy theme remove obsidian-veil` |
| --- | --- | --- |
| Black Ribbons, Black Dune (in the repo) | Cloned with the theme | Removed with the theme folder |
| Resend (not in the repo), plus any local extras whose originals are in `~/Pictures/obsidian-veil/` | Built in the background by the hook if missing (from local originals when available, otherwise downloaded). After a failure, retried at the next `theme set`, at most once an hour | Removed by the hook at the next theme switch or next login (post-boot hook `50-obsidian-veil-cleanup`), because `omarchy theme remove` has no hook of its own |

Only files created by the project and left unchanged are removed. The wallpaper currently on screen stays until you change it. Originals in `~/Pictures/obsidian-veil/` are never touched. Download log: `~/.local/state/obsidian-veil/auto-wallpapers.log`. To turn off automatic downloads: `touch ~/.local/state/obsidian-veil/no-auto-wallpapers`.

On a new machine the hook does not exist until `enable-extras.sh` has run once; `omarchy theme install` cannot install hooks by itself.

## Tools

- `apply.sh`: apply the theme with an error check.
- `validate.sh [--installed]`: static checks of the theme files and, with `--installed`, of the installed theme and hooks.
- `build.sh`: re-render `vscode-theme.json` and the wallpapers. It writes into the installed theme by default; set `OV_THEME_SRC` to a working copy of the theme repository when developing it.

To add your own wallpaper: put the original in `~/Pictures/obsidian-veil/` (or set `SB_ORIGINALS_DIR`), add one line to the `WALLPAPERS` list in `build.sh`, then run `build.sh`.

## Switching themes and updating Omarchy

**Switching themes.** The Obsidian Veil extras exist only while this theme is active:

| Action | Result (tested) |
| --- | --- |
| Switch to another theme (menu or `omarchy theme set`) | Borders, corners, animations, opacity, bar, menus, icons and VS Code colours follow that theme |
| Switch back to Obsidian Veil | Everything returns automatically through the hook; Omarchy remembers the last wallpaper |
| Several quick switches in a row | Safe: the hook waits for the `omarchy-theme-set` lock and acts only if Obsidian Veil is still active |
| `omarchy theme bg next`, `hyprctl reload`, `omarchy theme refresh` | Extras stay active, nothing is duplicated |
| Log out / reboot | Extras stay active; the menu font is read when the shell starts |

What carries over to other themes: VS Code and foot fonts (app settings, not part of a theme). The IBM Plex Sans menu font also stays until you log in again.

**Updating Omarchy.** `omarchy update` and its migrations do not remove user themes, hooks or user wallpapers. Some migrations run `omarchy theme refresh`, which triggers the hook and reinstalls the extras. The risk lies in future Omarchy versions changing an integration point (shell override format, menu font variable, border template, hook mechanism). To check:

```bash
~/obsidian-veil-extras/scripts/check-compat.sh                   # read-only
~/obsidian-veil-extras/scripts/enable-extras.sh --update-check   # optional: run it after every omarchy update
```

The second command installs `check-compat.sh` as a `post-update` hook. It sends a notification only when something broke, and `rollback.sh` removes it. If a check fails, the core look usually still works; run `omarchy theme set tokyo-night` if needed and open an issue. If Omarchy's VS Code template changes, `check-compat.sh` says so: run `scripts/build.sh`, commit, push, then `omarchy theme update`.

## Rollback

```bash
~/obsidian-veil-extras/scripts/rollback.sh --dry-run
~/obsidian-veil-extras/scripts/rollback.sh                 # or: --to tokyo-night if there is no backup
```

Rollback:
1. Returns to the previous theme and wallpaper through `omarchy theme set`, which also restores VS Code, the terminal, GTK and Brave.
2. Removes the hooks, the generated wallpapers and the theme clone. Each is removed only if it is still exactly as installed; anything you changed is moved to the backup folder.
3. Restores the VS Code and foot font lines.

VS Code's `settings.json` is never overwritten and backups are never deleted. Rollback can be run from a TTY (`Ctrl+Alt+F3`). The Plex Sans menu font stays in the Hyprland environment until you log in again.

Manual emergency fallback: `omarchy theme set tokyo-night`.

## Files touched

| By | Path |
| --- | --- |
| `omarchy theme install` | `~/.config/omarchy/themes/obsidian-veil/` (git clone) |
| `enable-extras.sh` | `~/.config/omarchy/hooks/theme-set.d/50-obsidian-veil-extras`, `~/.config/omarchy/hooks/post-boot.d/50-obsidian-veil-cleanup`, `~/.config/omarchy/backgrounds/obsidian-veil/`, `~/.cache/obsidian-veil/wallpapers/` |
| `typography.sh` | 7 font keys in `~/.config/Code/User/settings.json`, the `font=` line in `~/.config/foot/foot.ini` |
| project scripts | `~/.local/state/obsidian-veil/` (backups with mode 700, manifests) |
| `omarchy theme set` (official) | `~/.local/state/omarchy/current/*`, VS Code `colorTheme` + `~/.vscode/extensions/omarchy-theme/`, `~/.claude/themes/omarchy.json`, gsettings, Brave colour policy, Obsidian/fcitx5 themes |

Never touched: `~/.config/hypr/*`, `~/.config/omarchy/shell.json`, the fontconfig `monospace` alias, keybindings, monitors, input, idle/lock.

