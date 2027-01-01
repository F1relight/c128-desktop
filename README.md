# Firelight C128 OS

A modern desktop for the Commodore 128, with a dock at the bottom of the screen.
It runs in native C128 mode on the 40-column screen and is controlled with a joystick or a mouse.

**This is a beta.** Keep a backup of any disk you use it with.

## Download

All three disk images hold the same files; click the one for your drive.

| Download | For |
|---|---|
| [**c128-os.d64**](https://github.com/F1relight/c128-desktop/releases/download/v1.2-beta3/c128-os.d64) | 1541 |
| [**c128-os.d71**](https://github.com/F1relight/c128-desktop/releases/download/v1.2-beta3/c128-os.d71) | 1571 |
| [**c128-os.d81**](https://github.com/F1relight/c128-desktop/releases/download/v1.2-beta3/c128-os.d81) | 1581 |

They are also in the ZIP file you get with **Code > Download ZIP**.

![Firelight C128 OS with a disk window](screenshot.png)

## Starting

Put the disk in drive 8 and switch on or reset the C128. It starts by itself.

- Joystick in port 2, or a 1351 mouse in port 1
- The programs on the disk belong together. Do not mix files from different versions.

## On a CMD HD

You can also run C128 OS from your own CMD HD, or from a drive emulator that acts as one. This example uses drive 10:

1. Start C128 OS from the disk in drive 8.
2. Double-click drive 8, then choose **File > Select all**.
3. Click **Copy**, then click the icon of drive 10.
4. Leave C128 OS. From now on, start it with `RUN"DESKTOP",U10`.

The files go to the partition and folder that is open on the HD. Keep them all together there, and make that the default partition, so that C128 OS can find its programs.

There is no ready-made HD image, because it would contain the CMD HD's own system software, which is not ours to share.

## Features

- Icons for drives 8 to 11, with the type of drive recognised
- Two disk windows side by side; drag files, folders or a whole selection from one to the other
- Copy, move, rename and delete files, and a trash can you can restore from
- The programs of C128 OS are protected against renaming and deleting on the drive you start from
- Copy, rename and format disks
- Find files on all drives
- Folders on 1581, CMD HD and SD2IEC drives; partitions on a CMD HD
- Notepad, with printing
- Writer, a word processor on the 80-column screen
- Four games: Minesweeper, Reversi, Solitaire and Blocks; a SID tune can keep playing
- Print a directory
- Shell with its own commands
- Calculator, SID player and settings
- Terminal with ANSI (on the 80-column screen) and PETSCII, and a phone book
- Works with JiffyDOS

## Recommended: pottendo's Pi1541

No real drive at hand? We recommend [pottendo-Pi1541](https://github.com/pottendo/pottendo-Pi1541), a drive emulator for the Raspberry Pi.
It can act as a 1541, 1571, 1581 or CMD HD, and it has a printer emulation that can send pages to a network printer.
C128 OS is tested on a real C128 with version 3.1 Beta 1.

## Printing

Printing uses a Commodore printer as device 4.
With the printer emulation of pottendo's Pi1541: mount the disk image first, then switch on the printer on its web page. After printing, press **Flush & Print** there.

## Known limits

- Two folders or partitions of the same drive cannot be open side by side.
- SD2IEC has not been tested on real hardware yet.

(c) 2026 Firelight