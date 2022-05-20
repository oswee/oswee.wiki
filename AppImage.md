# AppImage

Dowload AppImage into `~/Applications/` directory.

Place Desktop Entry file into `~/.local/share/applications/`

Make sure you don't use icon file name with extension. Remove the extension if so.

Icons should go into `~/.local/share/icons/hicolor/16x16/apps/application.png`

Reload Sway

If the icons still not presented in Wofi, try to place the application icon into `~/.icons/obsidian.png`

The issue could be related to `XDG_DATA_DIRS` missing the path to the `hicolor` icon directories.

Use `env | grep XDG` to list the variables.
