# Firelight C128 OS

A modern desktop for the Commodore 128, with a dock at the bottom of the screen.
It runs in native C128 mode on the 40-column screen and is controlled with a joystick or a mouse.

**This is a beta.** Keep a backup of any disk you use it with.

## Download

All images hold the same files; click the one for your drive.

| Download | For |
|---|---|
| [**c128-os.d64**](https://github.com/F1relight/c128-desktop/releases/download/v1.2-beta4/c128-os.d64) | 1541 |
| [**c128-os.d71**](https://github.com/F1relight/c128-desktop/releases/download/v1.2-beta4/c128-os.d71) | 1571 |
| [**c128-os.d81**](https://github.com/F1relight/c128-desktop/releases/download/v1.2-beta4/c128-os.d81) | 1581 |
| [**c128-os-hd.zip**](https://github.com/F1relight/c128-desktop/releases/download/v1.2-beta4/c128-os-hd.zip) | CMD HD image (`.dhd`) for a PiCMD HD / Pi1541 |

The three disk images are also in the ZIP file you get with **Code > Download ZIP**.

![Firelight C128 OS with a disk window](screenshot.png)

**Commander**, the file manager with two lists, here copying to the RAM disk:

![Commander with two lists](commander.png)

**RAM disk** in a REU, switched on in Settings:

![Settings with the RAM disk switched on](ramdisk.png)

**About**, with a REU and a memory card with banks 2 and 3:

![About C128 OS](about.png)

## Starting

Put the disk in drive 8 and switch on or reset the C128. It starts by itself.

- Joystick in port 2, or a 1351 mouse in port 1
- The programs on the disk belong together. Do not mix files from different versions.

## On a CMD HD

**With a PiCMD HD**, for example pottendo's Pi1541 set up as a CMD HD: unpack `c128-os-hd.zip`, put `c128-os.dhd` with your other HD images and mount it. If the HD is drive 10, start it with `RUN"DESKTOP",U10`.
It is a separate image, so your own HD image stays as it is. The boot ROM of the CMD HD is not included. The HD-DOS on the image is (c) Creative Micro Designs.

**With your own HD.** You can also run C128 OS from your own CMD HD, or from a drive emulator that acts as one. This example uses drive 10:

1. Start C128 OS from the disk in drive 8.
2. Double-click drive 8, then choose **File > Select all**.
3. Click **Copy**, then click the icon of drive 10.
4. Leave C128 OS. From now on, start it with `RUN"DESKTOP",U10`.

The files go to the partition and folder that is open on the HD. Keep them all together there, and make that the default partition, so that C128 OS can find its programs.

## Features

- Icons for drives 8 to 11, with the type of drive recognised
- Two disk windows side by side; drag files, folders or a whole selection from one to the other
- Commander, a file manager with two lists side by side and buttons for copy, move, rename, delete and more
- RAM disk in a REU (a RAM expansion unit), used like any other drive
- Support for the FREU cartridge, used as a REU
- RAM banks 2 and 3 as a cache, if you have a memory card with them: programs you have opened start again without loading from disk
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

## RAM disk

With a REU, open **Settings** and set the RAM disk to **On**. Choose **Save** there to have it every time you start.

- Everything on it is lost when you switch off the C128. Copy what you want to keep to a real disk.
- It has no folders. To run a program that is not an `.APP`, copy it to a real disk first.
- If the REU is not empty, C128 OS asks before using it.
- **With an Ultimate II+L it can hang**, for example when you copy several files. Leave it off there if you have problems.

## Printing

Printing uses a Commodore printer as device 4.
With the printer emulation of pottendo's Pi1541: mount the disk image first, then switch on the printer on its web page. After printing, press **Flush & Print** there.

## Known limits

- In the disk windows, two folders or partitions of the same drive cannot be open side by side. In Commander they can, but only for single files, not for whole folders or REL files.
- The RAM disk can hang with the REU of an Ultimate II+L.

(c) 2027 Firelight