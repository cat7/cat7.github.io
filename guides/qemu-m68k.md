---
layout: page
title: QEMU 68k Macs
---

*System 7, Mac OS 8 and A/UX on thirteen 68k Macintosh models in qemu-system-m68k (m68k-rom, branch q700), with its launcher, on macOS and Windows hosts.*

## Introduction

Unlike Basilisk II, this build emulates particular 68k Macs, chip by chip, and each one starts from its own Apple ROM. That makes it the choice for running a system as it ran on a particular model, and for A/UX.

| Model | CPU | ROM |
|---|---|---|
| Macintosh II | 68020 | Mac II or Mac IIx ROM |
| Macintosh IIx, IIcx | 68030 | Mac IIx ROM |
| Macintosh IIfx | 68030 | Mac IIfx ROM |
| Macintosh LC | 68020 | LC ROM |
| Macintosh LC II | 68030 | LC II ROM |
| Macintosh LC III | 68030 | LC III ROM |
| Macintosh LC 475 | 68LC040 | LC 475 ROM |
| Quadra 700, Quadra 900 | 68040 | Quadra 700/900 ROM |
| Quadra 950 | 68040 | Quadra 950 ROM |
| Quadra 840AV | 68040 | Quadra 660AV/840AV ROM |
| Quadra 800 | 68040 | Quadra 800 ROM |

Every model starts System 7 from SCSI disks, CD-ROMs and floppies. The Quadras run Mac OS 8.1, and A/UX 3.0.1 runs on the Quadra 700. The Quadra 840AV also has its sound and video inputs and Apple's TV/FM Radio card.

Everything is set up and started from a launcher, "Qemu-system-m68k GUI". You don't need to write command lines, but the launcher always shows the command it runs.

![Mac OS 8.1 on the Quadra 840AV](images/m68k_q840av_os81.png)

## What you need

- **The build**, from the [m68k-rom releases](https://github.com/cat7/m68k-rom/releases):
  - `qemu-system-m68k-macOS-universal.zip` for macOS 26 (Tahoe) or later, on Apple silicon or Intel.
  - `qemu-system-m68k-Windows-x64.zip` for 64-bit Windows 10 and 11.
- **A ROM image for each model** you want to run (not included), as listed above.
- **The system software** as disk images: a hard disk image, an install CD image (System 7.5.3 and Mac OS 8.1 start from CD), or install floppy images.

The build also contains:

- `declrom` and `declrom-pds`, the card ROMs for the shared folder and for printing;
- `Host Printer.img`, a floppy image with the Host Printer driver;
- `ffmpeg` and `ffprobe`, for the Quadra 840AV's video and sound inputs.

## Installation

### macOS

1. Unzip the download and move the folder to Applications (or anywhere else). Keep everything in it together, and put your ROM files in it.
2. Run **RunMeFirst** once. It removes the download quarantine so the emulator can start. macOS first says it cannot check RunMeFirst: click **Done**, open System Settings > Privacy & Security, click **Open Anyway** next to RunMeFirst and confirm.
3. Open **Qemu-system-m68k GUI**.

### Windows

1. Unzip the download to a folder such as `C:\qemu-m68k`, and put your ROM files in it.
2. Start **Qemu-system-m68k GUI.exe**. Windows SmartScreen may warn about an unknown publisher; choose "More info" > "Run anyway".

<!-- screenshot: images/m68k_launcher_main.png, the launcher's main window -->

## Making a machine

Press **New machine…** and give it a name. Each machine gets its own folder inside `Machines`, next to the launcher, holding its settings and its PRAM.

Select the machine and press **Edit…** (or double-click it) to change its settings. The tabs are described below.

### Machine

- **Machine:** the model.
- **ROM:** the model's ROM image.
- **Memory (MB):** up to Apple's maximum for the model, for example 68 MB on the Quadra 700, 136 MB on the Quadra 800 and 256 MB on the Quadra 900 and 950. The Quadra 840AV takes up to 128 MB. The LCs take only the sizes their real memory made: LC 2, 4, 6 or 10 MB; LC II 4, 6 or 8 MB; LC III 4 to 36 MB.
- **PDS slot** (the LCs) or **NuBus slot** (Mac II family and Quadra 840AV): empty, or an Ethernet card. On the 68020 models (Mac II, LC) the card needs classic AppleTalk and MacTCP, because Open Transport needs a 68030.
- **PRAM file:** each machine keeps its PRAM (startup disk, monitor depth, control panel settings) in its folder. **New blank PRAM…** starts it fresh.
- **Run at real-machine speed:** for software that times itself against the clock, such as system versions that otherwise stop with a "divide by zero" error. Off by default; the ROMs themselves don't need it.

### Display

- **Screen:** the Apple monitor connected to the built-in video: 12" RGB (512 × 384), 13" RGB/VGA (640 × 480), 15" Portrait (640 × 870), 16" Color (832 × 624) or 21" Color (1152 × 870), as far as the model supports it. Choose the colour depth in Mac OS, in the Monitors control panel.
- **Video memory** (LCs and Quadra 840AV): what Apple fitted, or the upgrade, which gives more colours.
- **Display:** `cocoa` or `sdl` on macOS, `sdl` or `gtk` on Windows. **Swap Option and Command** works with `cocoa`.
- **Mouse speed:** the pointer's speed, as a percentage of the host's.

The Mac II family has no built-in video; it gets a NuBus video card in slot 9.

### Drives

- **SCSI:** hard disks and CD-ROMs on IDs 0 to 6. The standard IDs are 0 for the hard disk and 3 for the CD-ROM. The Quadra 900 also has an external SCSI bus. **Create new disk image…** makes an empty hard disk.
- **Floppy drives:** two drives, with raw 400K, 800K, 720K and 1.44 MB images. The Mac can initialize all of them. **Read only** throws changes away.

The Mac starts up from a bootable floppy first, then from the CD-ROM with the highest SCSI ID, unless another disk is chosen in the Startup Disk control panel.

While a machine runs, the main window shows its floppy drives. **Insert…** puts in the next disk, for installing from a set of floppies; drag the previous one to the Trash in the Mac first. **Eject** takes one out.

### Network & sound

- **Network:** the default (user mode, also called slirp) works without any setup; the host is `10.0.2.2`. On macOS, the vmnet modes put the Mac on your real network; they need the administrator password, so the machine starts in Terminal.
- **Card MAC address:** give each machine its own when several share a vmnet network.
- **Port forwarding:** for example host 8080 to guest 80. Default network mode only.
- **Sound:** the Mac's sound goes to the host. **Enhanced ASC** on the Quadra 800 and LC 475 can be turned off.

### AV input (Quadra 840AV)

- **Video input** and **Sound input:** a camera or microphone of the host, or a stream (a file or a web address) played through ffmpeg. macOS asks once for the camera and microphone.
- **Apple TV/FM Radio card:** Apple Video Player and Apple FM Radio tune channels and stations. Nothing comes in through an antenna: **Load stations file…** tells the launcher what plays where, and when the Mac tunes there, the launcher plays it into the Mac. As on a real 840AV, the radio is heard only with sound playthrough of the sound input switched on.

The stations file is a plain text file with one station per line: where it plays, what plays, and an optional name.

```
98.5 https://example.com/stream.mp3    # Jazz
101.1 Music/song.mp3                   # My song
channel 4 /Users/me/Movies/news.mp4    # News
cable 23 test
```

- **Where:** an FM frequency from 87.5 to 108 MHz, `channel` 2 to 69, or `cable` 1 to 125.
- **What:** a web address, a file (a path without a leading `/` is relative to the stations file), or `test` for a test picture and a 440 Hz tone.
- **Name:** text after ` #`, shown in the launcher while it plays.

An `.m3u` or `.m3u8` playlist works too. A title that starts with a station puts the entry there (`#EXTINF:-1,98.5 Jazz FM`). Other entries get free FM frequencies, or free TV channels when their `group-title` contains "TV".

### Shared folder

- **Disk on the Mac's desktop (virtio-9p):** the folder appears in the Finder as a disk, read and write, with file types and resource forks, on every model, with 32-bit addressing on or off. On the LCs it needs the Ethernet card in the PDS slot, which then carries the shared folder too.
- **Serve over FTP:** in the Mac, connect to `ftp://10.0.2.2/` in passive mode (default network mode; `:2121` when port 21 is taken on the host). Use an FTP program such as Fetch or Anarchie.

### Printer

The Mac prints on a printer of the host, or saves its pages as PDF files. On the Mac:

1. Attach `Host Printer.img` as a floppy.
2. Copy **Host Printer** into the System Folder (**Host Printer GX** on a Mac running QuickDraw GX), and restart.
3. Choose **Host Printer** in the Chooser.

### Advanced

- **Additional command line arguments:** added at the end, for example `-serial stdio`.

## Installing System 7.5.3 or Mac OS 8.1

1. Make a machine, for example a Quadra 700 or Quadra 800, with your ROM and 64 MB of memory.
2. In **Drives**, press **Create new disk image…** and make a hard disk of 500 MB or more on SCSI ID 0. Put the install CD image on SCSI ID 3.
3. Press **Start this Mac**. It starts from the CD. Open **Apple HD SC Setup** or **Drive Setup** from the CD and initialize the hard disk.
4. Run the installer and install to the hard disk. Shut down when it is done.
5. Remove the CD, and start again.

## Starting without the launcher

The launcher writes a `run.command` file (on Windows, `run.bat`) into each machine's folder with the exact command line. **Start in Terminal** runs it in a terminal window, and **Copy command** copies it as one line.

## Known issues

- An LC II with 10 MB of memory doesn't size its memory right yet.
- The LC 475 runs with at most 32 MB for now.
- Two bootable system CDs at once can leave the Mac at the flashing "?".

[Back to all guides](../)
