# Waybar

Floating frosted-glass islands for [Waybar](https://github.com/Alexays/Waybar) on Hyprland, in dark indigo, lavender and teal.

![The three parts of the bar: workspaces and launchers, clock, and status](screenshots/waybar.png)

*The left, centre and right of the bar, with the empty space between them trimmed.*

The day name changes colour through the week, in ROYGBIV order:

![Sunday to Saturday, coloured red to violet](screenshots/weekdays.png)

## What's on it

- **Left:** workspaces, app launchers that show their brand colour on hover, and the window title
- **Centre:** date and time, with a calendar on hover
- **Right:** network speed, volume, microphone, tray, and power (left-click locks, right-click shuts down)

## Using it

Clone into `~/.config/waybar`. It needs Hyprland, plus the Inter, Font Awesome 7 and MesloLGS Nerd Font fonts.

- The blur comes from two `layerrule` lines in my [hypr](https://github.com/dannygils/hypr) config. Without them, the islands are see-through but not frosted.
- The colours are defined at the top of `style.css`.
- The launchers in `config.jsonc` are the apps I use, so swap in your own.
- **Reloading Waybar closes any app you started from its launchers.** Save your work first.

## Matching themes

[mako](https://github.com/dannygils/mako) · [wofi](https://github.com/dannygils/wofi) · [alacritty](https://github.com/dannygils/alacritty) · [hypr](https://github.com/dannygils/hypr)
