### `~/.config/i3/config`

For the main i3 colors, I use the following. Note that since I hide titlebars, the titlebar colors are not tested. `split ind` is the color of the border that indicates where new windows will be tiled. See the i3 docs for more detail.

```ini
#                           titlebar colors        split ind     border
#                       -----------------------------------------------
client.focused          #BF472C #D47D49 #F2DDBC     #F5BB89     #BF472C
client.focused_inactive #A67458 #E0CCAE #8A7B85     #573E55     #573E55
client.unfocused        #A67458 #E0CCAE #8A7B85     #573E55     #573E55
client.urgent           #FF7477 #AF0032 #F2DDBC     #AF0032     #AF0032
client.placeholder      #000000 #0f0908 #F2DDBC     #000000     #0f0908
# This one only takes a single color.
client.background       #F5BB89
```

For `i3bar`, I currently use the following mellow colors:
```
bar{
    colors {
        background  #66292F
        statusline  #F5BB89
        separator   #8A7B85

        focused_workspace  #BF472C #8A4B53 #F2DDBC
        active_workspace   #8A7B85 #BF472C #A67458
        inactive_workspace #573E55 #573E55 #F5BB89
        urgent_workspace   #FF7477 #AF0032 #F2DDBC
    }
}
```

### `~/.config/i3status/config`
My i3bar runs the default `i3status` command to get system info. i3status has it's own color definitions as well:

```
general {
        colors = true
        color_good = "#84BF40"
        color_bad = "#FF7477"
        color_degraded = "#BF472C"
}
```

