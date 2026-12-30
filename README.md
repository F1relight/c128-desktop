# C128 Desktop

A desktop for the Commodore 128 in the style of AmigaOS Workbench, with a dock at the bottom of the screen.
It runs in native C128 mode on the 40-column screen and is controlled with a joystick or a mouse.

**This is a beta.** It has mostly been tested in the VICE emulator. Keep a backup of any disk you use it with.

![C128 Desktop with two disk windows](screenshot.png)

## Features

- Drive icons on the desktop for drives 8 to 11, with the type of drive recognised
- Two disk windows side by side; drag files, folders or a whole selection from one to the other
- Copy, move, rename and delete files, with a progress window
- Trash that can be put back
- Copy, rename and format disks
- Notepad, calculator, settings and a shell with its own commands
- Partitions on CMD HD drives, and the clock of a drive that has one
- Works with JiffyDOS

## Files

The downloads are on the Releases page.

| File | For |
|---|---|
| `c128-desktop.d64` | 1541 disk image |
| `c128-desktop.d71` | 1571 disk image |
| `c128-desktop-hd.zip` | CMD HD image (unzip it first), set up as drive 10 |
| `desktop.prg` | The main program only; it needs the other files from the disk images |

## Starting

- **Disk:** put the disk in drive 8 and switch on or reset the C128. It starts by itself.
- **HD image:** mount it as drive 10 and type `BOOT U10`.

All `.APP` and `.CLI` files belong to the `DESKTOP` file of the same version. Do not mix files from different versions.

## Known limits

- Two folders or partitions of the same drive cannot be open side by side.
- After choosing Delete in the File menu, confirm with the Delete button in the window.

(c) 2026 Firelight
