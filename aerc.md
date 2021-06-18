[aerc](https://git.sr.ht/~sircmpwn/aerc) is a TUI (terminal user interface) email client with SMTP/IMAP support.

The interface is built using [tcell](https://github.com/gdamore/tcell) and colors are configured via [stylesets](https://man.archlinux.org/man/aerc-stylesets.7.en). You need to configure `styleset-dirs` in the main config file, and put the following in one of those folders, in a file named `mellow` (or whatever you like) and set `styleset-name` to match this in the config file).

```
# 
# aerc mellow styleset
# 
# This styleset uses the terminal defaults as its base.
# More information on how to configure the styleset can be found in
# the aerc-styleset(7) manpage. Please read the manual before
# modifying or creating a styleset.

*.default=true
*.selected.bg = fuchsia
*.selected.fg = yellow

title.reverse=true
header.bold=true

*error.bold=true
error.fg=red
warning.fg=yellow
success.fg=green

statusline*.default=true
statusline_default.bg = gray
statusline_default.fg = yellow
statusline_error.fg=red
statusline_error.reverse=true

msglist_unread.bold=true
msglist_deleted.fg=gray

completion_pill.bg = gray

tab.bg = gray
tab.fg = yellow
border.bg = gray

selector_focused.reverse=true
selector_chooser.bold=true
```

**NOTE:** tcell uses w3c color names not X11/Linux color names, so magenta -> fuchsia, cyan -> aqua, green -> lime