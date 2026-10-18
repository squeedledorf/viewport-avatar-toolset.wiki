VATs installs for your user only: a `Setup.exe` on Windows, an `.AppImage` on Linux. Nothing needs
administrator rights. Once installed, VATs updates itself: it tells you when a new version is out and
installs it when you say so.

> Related articles: [First steps](first-steps), [Projects and files](projects-and-files), [Troubleshooting](troubleshooting)

## Requirements

- A graphics driver with **OpenGL 3.3** (core profile) or newer.
- Linux: x86_64, glibc 2.35 or newer (Ubuntu 22.04 and later), X11 or Wayland, and FUSE 3 (the
  `fusermount3` command; desktop distributions have it).
- Windows: 64-bit Windows 10 or 11.

A macOS build is not yet available.

## Usage

### Windows

1. Download `ViewportAvatarToolset-win-Setup.exe` from the [releases page](https://github.com/squeedledorf/viewport-avatar-toolset/releases/latest).
2. Run it. It asks nothing: it installs into `%LocalAppData%\ViewportAvatarToolset`, adds VATs to the
   Start menu and the desktop, and starts it.

Windows may warn that the installer is from an unknown publisher (SmartScreen): choose **More info →
Run anyway**. VATs is not code-signed.

**Without installing:** `ViewportAvatarToolset-win-Portable.zip` runs from any folder, a USB stick
included. Unpack it and run `Viewport Avatar Toolset.exe`. It updates itself too.

### Linux

1. Download `ViewportAvatarToolset.AppImage` from the [releases page](https://github.com/squeedledorf/viewport-avatar-toolset/releases/latest).
2. Put it where you keep programs, for example `~/Applications`, and make it executable:
   `chmod +x ~/Applications/ViewportAvatarToolset.AppImage`
3. Run it (double-click it, or start it from a terminal).

For a menu entry, use **Edit → Preferences... → Project files → Open .vat Files with VATs** (see below).

### Updating

The first time VATs starts, it asks whether it may look for a new version each time it starts. It
asks GitHub, where VATs is published; nothing about you or your work is sent. You can change the
answer in **Edit → Preferences... → Project files → Updates**, and **Help → Check for Updates...**
looks at any time.

When a new version is out, the **Updates** window shows what changed:

- **Install** downloads it (only the changes, when it can) while you keep working.
- **Restart Now** puts it in place and starts it; it asks about unsaved work first. **Later** puts it
  in place the next time VATs starts.
- **Skip This Version** stops it being offered at startup.

The first time a new version runs, the **Welcome** window shows what changed in the last five
versions.

Your settings, libraries and autosaves live in your home folder, not in the program folder, so every
version finds them; see [Projects and files: Data folders](projects-and-files#data-folders).

**From VATs 0.4.1 or older:** those came as a `.zip` or `.tar.xz` folder, which cannot update itself.
Install 0.5.0 or newer once as above; your settings and libraries carry over. Then delete the old
folder.

### Uninstalling

1. If you registered the file types, press **Remove** in **Edit → Preferences... → Project files**
   first.
2. Windows: **Settings → Apps → Installed apps → Viewport Avatar Toolset → Uninstall**. Linux: delete
   the `.AppImage`.
3. To remove your data too, delete the folders listed in [Projects and files: Data folders](projects-and-files#data-folders).

## Configuration

### Opening project files by double-click

**Edit → Preferences... → Project files → Open .vat Files with VATs** registers the file types
for the current user, pointing at the copy of VATs you are running. **Remove** undoes it.

| | Linux | Windows |
|---|---|---|
| Registers | `.vat` | `.vat` |
| Writes | `~/.local/share/applications/viewport-avatar-toolset.desktop` (a menu entry that starts the AppImage), `~/.local/share/mime/packages/viewport-avatar-toolset.xml` and the VATs icon in every size under `~/.local/share/icons/hicolor/`, then runs `update-mime-database`, `update-desktop-database` and `xdg-mime default` | keys under `HKEY_CURRENT_USER\Software\Classes`; the icon comes from `vats.exe` |
| Remove | deletes those files, icons included | deletes VATs' keys and the extensions' link to them; an extension that another program has taken since is left alone |

Updates keep the same place, so the entry keeps working. If you move the AppImage, press the button
again so the entry points at the new place.

## Troubleshooting

### "OpenGL 3.3 is not available"

The graphics driver offers an older OpenGL, or none. Update the driver. Virtual machines and some
remote-desktop sessions offer only an old OpenGL; see [Troubleshooting: VATs does not start](troubleshooting#vats-does-not-start).

### The AppImage does not start: "AppImages require FUSE to run"

The system has no FUSE (some minimal installs and containers). Install your distribution's `fuse3`
package, or run it unpacked each time: `./ViewportAvatarToolset.AppImage --appimage-extract-and-run`.

### Help → Check for Updates... is missing

This copy of VATs was not installed as above: an old `.zip` or `.tar.xz` folder, or VATs built from
source. Install the latest release once.

### Double-clicking a .vat file opens something else

Another program owns the file type, or the VATs entry points at an AppImage that has moved. Press
**Open .vat Files with VATs** again in the copy you want to use.

## See also

- [First steps](first-steps)
- [Command line](command-line)
- [Troubleshooting](troubleshooting)
