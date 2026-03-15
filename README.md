# XkbCustomLayoutSwitchKeys
This project shows how to modify XKB config files to add a custom key combination to switch keyboard layouts (languages) on Linux.

The idea is to use "Win/Menu" config entry (named "win_menu_select") as a template, copy and customize it. The following config files are affected:
- /usr/share/X11/xkb/symbols/group
- /usr/share/X11/xkb/rules/base
- /usr/share/X11/xkb/rules/base.lst
- /usr/share/X11/xkb/rules/base.xml
- /usr/share/X11/xkb/rules/evdev
- /usr/share/X11/xkb/rules/evdev.lst
- /usr/share/X11/xkb/rules/evdev.xml

## Examples

Both original and patched files are included to demonstrate the idea.

### caps_menu_select

Pressing **Caps Lock** selects first layout. Pressing **Menu** selects second layout.

### muhe_henk_select

Reusing Japan-specific keys of a Fujitsu UH-X laptop to switch layouts.
Pressing **無変換** (*Muhenkan*, left to the Space) selects first layout. Pressing **変換** (*Henkan*, right to the space) key selects second layout.
