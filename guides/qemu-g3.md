---
layout: page
title: QEMU Power Mac G3 (beige, Apple ROM)
---

*Mac OS, Mac OS X and Rhapsody on qemu-system-ppc (branch G3-rom), with its launcher, on macOS and Windows hosts.*

## Introduction

This build emulates a beige Power Mac G3 ("Gossamer") with one PowerPC 750 CPU, up to 2047 MB of memory, the onboard ATI Mach64 Rage Pro graphics, IDE and SCSI drives, a floppy drive, sound and Ethernet. It starts from the real Apple ROM of the Beige G3, which you supply.

It runs:

- Mac OS 8 to 9.2
- Mac OS X Developer Preview 1 to 4
- Mac OS X Server 1.0 to 1.2v3 (Rhapsody)
- Mac OS X 10.0 to 10.2
- various PowerPC Linux distributions

Everything is set up and started from a launcher, "Qemu-system-ppc G3 rom GUI". You don't need to write command lines, but the launcher always shows the command it runs.

![Mac OS 9.2 on the G3 with the shared folder ("Host") on the desktop](images/g3_os92_desktop.png)

## What you need

- **The build**, from the [G3-rom releases](https://github.com/cat7/qemu/releases?q=G3-rom&expanded=true):
  - `qemu-system-ppc-G3-rom-macOS-universal.zip` for macOS 26 (Tahoe) or later, on Apple silicon or Intel.
  - `qemu-system-ppc-G3-rom-Windows-x64.zip` for 64-bit Windows 10 and 11.
- **A Beige G3 ROM image** (required, not included): the 4 MB version 3 ROM, `PowerMacG3v3.ROM`.
- **Graphics card ROMs** (optional, not included):
  - an ATI Mach64 Open Firmware FCode ROM for the onboard graphics. With it, Apple's ATI driver draws faster. It is tested with the Mach64 3D Rage "GT" FCode ROM (ATI p/n 109-39200-00).
  - an ATI Rage 128 Pro ROM, for a second graphics card and a second screen.
- **An install CD image** of the system you want (.iso, .toast, .cdr or .dmg). The launcher makes the empty hard disk for you.

The build includes `virtio-9p.rom`, which the shared folder needs.

## Installation

### macOS

1. Unzip the download and move the folder to Applications (or anywhere else). Keep everything in it together, and put your ROM files in it.
2. Run **RunMeFirst** once. It removes the download quarantine so the emulator can start. If macOS refuses to open RunMeFirst itself, go to System Settings > Privacy & Security and press "Open Anyway".
3. Open **Qemu-system-ppc G3 rom GUI**.

### Windows

1. Unzip the download to a folder such as `C:\qemu-G3-rom`, and put your ROM files in it.
2. Start **Qemu-system-ppc G3 rom GUI.exe**. Windows SmartScreen may warn about an unknown publisher; choose "More info" > "Run anyway".

<!-- screenshot: images/g3_launcher_main.png, the launcher's main window -->

## Making a machine

Press **New machine…** and give it a name. Each machine gets its own folder inside `Machines`, next to the launcher, holding its settings, its PRAM (startup disk, network settings, time zone) and its Open Firmware NVRAM.

Make a separate machine for each system. Mac OS X rewrites the Open Firmware settings, and classic Mac OS can hang during startup on settings Mac OS X left behind.

Select the machine and press **Edit…** (or double-click it) to change its settings. The tabs are described below.

### Machine

- **System:** Mac OS 8 to 9, Mac OS X 10.0 to 10.2, OSX Server 1.2v3, Linux or Other. It only fills in a starting memory size and speed limiter setting; you can change both.
- **Memory:** up to 2047 MB. The real machine takes 768 MB.
- **ROM (required):** your `PowerMacG3v3.ROM`.

<!-- screenshot: images/g3_tab_machine.png -->

### Display

- **Display:** `cocoa` or `sdl` on macOS, `sdl` or `gtk` on Windows. Or tick **Show this Mac's screen over VNC instead** and give a display such as `:1`.
- **Built-in ATI Mach64 GT:** **Use built-in ROM**, or **Select ROM** to load the Mach64 FCode ROM, so that Apple's ATI driver draws faster.
- **Enable dual screen:** adds an ATI Rage 128 Pro as a second card, with its ROM and PCI slot. Select `sdl` as the display for two screens.

<!-- screenshot: images/g3_tab_display.png -->

### Drives

- **IDE:** hard disks and CD drives on the ATA bus. A .dmg hard disk is read-only.
- **SCSI:** hard disks and CD drives on the MESH SCSI bus. **Pretend** makes a drive report a real make and model (a Quantum disk, a Matsushita CD drive), which some old installers look for.
- **Floppy:** a raw 1440K or 720K floppy image.
- **Create new disk image…** makes an empty hard disk image. **Host drive…** gives a CD position the host's real optical drive.

The ROM starts from a floppy (when bootable), then SCSI, then IDE, unless another disk is chosen in the Startup Disk control panel. An empty hard disk has no System Folder, so with an install CD attached the machine starts from the CD.

<!-- screenshot: images/g3_tab_drives.png -->

### Network & sound

- **Network:** the default (user mode, also called slirp) works without any setup; the Mac gets its address by DHCP, and the host is `10.0.2.2`. On macOS, the vmnet modes put the Mac on your real network; they need your password at start.
- **Port forwarding:** for example host 8080 to guest 80, to reach a server running in the Mac. Default network mode only; host ports below 1024 need your password at start.
- **Sound interface:** the backend for the Mac's built-in sound (CoreAudio on macOS, DirectSound on Windows).
- **CD audio out:** audio CDs in IDE CD drives play through the sound interface.

<!-- screenshot: images/g3_tab_network.png -->

### Shared folder

A folder of the host, shared with the Mac.

- **Mac OS volume (virtio-9p):** for Mac OS 8.6 to 9.2. The folder appears on the desktop as a disk, read and write, with file types and resource forks.
- **Serve over FTP:** the folder is served over FTP. In the Mac, connect to `ftp://10.0.2.2/` (default network mode; `:2121` when port 21 is taken on the host). The Mac OS X Finder mounts FTP read-only; use an FTP program to upload. With a vmnet network, choose **All interfaces**, set a password, and use the host's own address.

### MIDI

Connects the Mac's modem port to the host's MIDI devices. **Output** plays what the Mac sends, **Input** sends to the Mac. In Mac OS, set up OMS with a MIDI interface on the modem port.

### Advanced

- **Speed limiter:**
  - **Normal (for Mac OS):** classic Mac OS measures the CPU speed at startup, and an emulated CPU that is too fast makes it fail later with "divide by zero" errors. The limiter slows the CPU only during that measurement.
  - **Off (for Mac OS X):** Mac OS X, Mac OS X Server and Linux run better without it.
  - **Fixed:** a set speed, for experiments.
- **Additional command line arguments:** anything extra for QEMU.

## Installing Mac OS 9.2

1. Make a machine with the system "Mac OS 8 to 9", 512 MB of memory, and your ROM.
2. In **Drives**, press **Create new disk image…** and make a hard disk of 2 GB or more on IDE. Put the Mac OS 9.2 CD image in a CD position.
3. Press **Start this Mac**. When the installer CD has started, open **Drive Setup** from the CD's Utilities folder and initialize the hard disk.
4. Run **Mac OS Install** and install to the hard disk. Shut down when it is done.
5. Start again. The machine now starts from the hard disk, because it holds a System Folder. To start from the CD again, choose it in the Startup Disk control panel.

## Installing Mac OS X, the developer previews and Mac OS X Server

The same steps, with these differences:

- Choose the matching system ("Mac OS X 10.0 to 10.2", "OSX Server 1.2v3", or "Other" for the developer previews), or set the **Speed limiter** to **Off** yourself.
- Use a separate machine for each system, as explained above.
- Prepare the hard disk with the installer's own disk tool.
- For older installers that look for particular hardware, put the hard disk and CD on **SCSI** with **Pretend** ticked.

## Starting without the launcher

The launcher writes a `run.command` file (on Windows, `run.bat`) into each machine's folder with the exact command line. You can start the machine from that file, or copy the command to run QEMU yourself.

## Known issues

- One CPU.
- Short system sounds under classic Mac OS can have audible glitches.

[Back to all guides](../)
