# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Overview

This is a [Waybar](https://github.com/Alexays/Waybar) configuration for a Hyprland (Wayland) desktop on NixOS. Waybar is a status bar; this repo defines its layout, module behavior, and visual theme.

## Files

- `config.jsonc` — Module layout and behavior (JSONC format: JSON with `//` comments)
- `style.css` — Visual styling using GTK3 CSS (not standard web CSS—some properties differ)

## Applying Changes

**Close apps started from the dock first.** Waybar terminates the process group of anything launched by an `on-click` when it reloads. On 2026-12-22 a SIGUSR2 reload closed Firefox, Steam and a running game. Assume a restart does the same.

List apps the running bar would take down (no output means it is safe):

```sh
pgrep -a -P "$(pgrep -o waybar)"
```

Then reload config and style:

```sh
pkill -SIGUSR2 waybar
```

Do not use `pkill -x waybar`: on NixOS the process is named `.waybar-wrapped`, so an exact match finds nothing.

To check a change without touching the running bar, start a temporary second one. It appears below the first and prints config and CSS errors:

```sh
timeout 7 waybar
```

## Architecture

### config.jsonc

The bar is split into three sections defined by `modules-left`, `modules-center`, and `modules-right`. Each entry references a module by name.

- **Built-in modules** use a namespace prefix (e.g. `hyprland/workspaces`, `clock`, `pulseaudio`, `network`, `tray`). Their options are documented in the [Waybar wiki](https://github.com/Alexays/Waybar/wiki).
- **Custom modules** use the `custom/` prefix (e.g. `custom/firefox`, `custom/power`). These are app launchers or utility buttons configured inline with `format`, `on-click`, and `tooltip` fields.

Key conventions in this config:
- Icons are Font Awesome or Nerd Fonts glyphs (MesloLGS Nerd Font); text is Inter, falling back to Roboto.
- `on-click` / `on-click-right` execute shell commands directly.
- `interval: 0` means the module is static (no polling).

### style.css

The bar itself is transparent. Four islands float on it: `#workspaces`, `#dock` (the `group/dock` launchers), `.modules-center` (clock) and `.modules-right` (status), plus `#submap` when a submap is active. Only islands have a background, border or shadow; modules inside them are plain text and icons.

- Colours are `@define-color` names at the top of the file. Use those instead of new hex values.
- Do not set `color` on `*`. It hits the labels inside workspace buttons directly and overrides the button colours.
- The focused workspace is `.active`; `.visible` is the one shown on the other monitor. `.focused` is Sway-only and never matches here.
- Font Awesome must come before Meslo in `font-family`. Both define U+E663, which is the Signal logo only in Font Awesome.
- Blur comes from the `layerrule` lines in `~/.config/hypr/hyprland.conf`. Keep shadow alpha below that file's `ignore_alpha` (0.3), or blur spills outside the islands.

The day name beside the clock is a separate module, `custom/weekday`, because the clock module cannot be styled per day. It gets a class from `.day0` (Sunday, red) to `.day6` (Saturday, violet), coloured in ROYGBIV order.

To add a launcher:

1. Define `custom/<name>` in `config.jsonc`, with `tooltip-format` for its name (`tooltip` is only an on/off switch).
2. Add it to the `modules` list of `group/dock`.
3. In `style.css`, add `#custom-<name>` to the launcher dock rule and give it a `:hover` colour.

## Conventions

- Use JSONC (not plain JSON) so comments remain valid.
- Icon glyphs come from [Nerd Fonts cheat sheet](https://www.nerdfonts.com/cheat-sheet).
- The palette comes from the wallpaper (`~/Pictures/cat_leaves.png`): dark indigo, lavender, slate and teal, with rose for muted, urgent and offline. `~/.config/mako/config` and the window borders in `hyprland.conf` use the same colours.
