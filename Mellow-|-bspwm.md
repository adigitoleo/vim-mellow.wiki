### `bspwm` is a stadalone window manager for X sessions

Here are some snippets from my config files that use the mellow palette.

---

`grep color ~/.config/bspwm/bspwmrc`

```ini
bspc config normal_border_color '#66292F'  # unfocused window
bspc config active_border_color '#66292F'  # focused, on unfocused monitor
bspc config focused_border_color '#FF7477'  # focused, on focused monitor
```

---

`~/.config/polybar/config` color section

```dosini
[colors]
background = #66292F
background-alt = #8A4B53
foreground = #F5BB89
foreground-alt = #A67458
warn = #D47D49
alert = #FF7477
```

Colors can be accessed via `${colors.<color>}` e.g. `${colors.alert}`.