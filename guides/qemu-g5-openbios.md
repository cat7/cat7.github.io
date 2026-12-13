---
layout: page
title: QEMU Power Mac G5 (OpenBIOS)
---

*Mac OS X on qemu-system-ppc64 (branch G5-openbios), with its launcher, on macOS and Windows hosts.*

## Introduction

This build emulates a Power Mac G5 (PowerMac7,3) with one or more PowerPC 970FX CPUs and up to 16 GB of memory. It has SATA, USB 2.0, sound, and an emulated ATI Radeon 9800 or Radeon 7000 graphics card, with OpenGL through the host for the Radeon 9800. It boots from OpenBIOS, a free Open Firmware that ships with the build, so no Apple ROM file is needed.

It runs:

- Mac OS X 10.3.9 to 10.5 (Leopard)
- various PowerPC Linux distributions

Everything is set up and started from a launcher, "Qemu-system-ppc64 G5 Openbios GUI". You don't need to write command lines, but the launcher always shows the command it runs.

![Mac OS X 10.5 on the G5 with the Radeon 9800](images/g5ob_leopard_desktop.png)

## What you need

- **The build**, from the [G5-openbios releases](https://github.com/cat7/qemu/releases?q=G5-openbios&expanded=true):
  - `qemu-system-ppc64-G5-openbios-macOS-universal.zip` for macOS 26 (Tahoe) or later, on Apple silicon or Intel.
  - `qemu-system-ppc64-G5-openbios-Windows-x64.zip` for 64-bit Windows 10 and 11.
- **Graphics card ROMs** (recommended, not included):
  - the ATI Radeon 9800, the accelerated card, with Quartz Extreme and OpenGL;
  - the ATI Radeon 7000 (RV100).
  - Put the `.rom` files in the build's folder. Without them the machine uses QEMU's standard VGA display.
- **An install DVD image** of Mac OS X 10.3.9 (the G5 build), 10.4 or 10.5, or of a PowerPC Linux distribution (.iso, .toast, .cdr or .dmg). The launcher makes the empty hard disk for you.

## Installation

### macOS

1. Unzip the download and move the folder to Applications (or anywhere else). Keep everything in it together.
2. Run **RunMeFirst** once. It removes the download quarantine so the emulator can start. If macOS refuses to open RunMeFirst itself, go to System Settings > Privacy & Security and press "Open Anyway".
3. Open **Qemu-system-ppc64 G5 Openbios GUI**.

### Windows

1. Unzip the download to a folder such as `C:\qemu-G5-openbios`.
2. Start **Qemu-system-ppc64 G5 Openbios GUI.exe**. Windows SmartScreen may warn about an unknown publisher; choose "More info" > "Run anyway".

<!-- screenshot: images/g5ob_launcher_main.png, the launcher's main window -->

## Making a machine

Press **New machine…** and give it a name. Each machine gets its own folder inside `Machines`, next to the launcher, holding its settings and its NVRAM.

Select the machine and press **Edit…** (or double-click it) to change its settings. The tabs are described below.

### Machine

- **Memory:** up to 16 GB. 2 GB is a good start for Mac OS X.
- **CPUs:** Mac OS X 10.3 uses at most 2. Tiger and Leopard use more; Leopard locks up above about 16. For more than 4 CPUs, tick the timer option below it; it avoids a boot stall in Tiger and a panic in Leopard.
- **OpenBIOS:** the firmware file; leave it at `openbios-qemu.elf`.

<!-- screenshot: images/g5ob_tab_machine.png -->

### Display

- **Display:** `cocoa` or `sdl` on macOS, `sdl` or `gtk` on Windows. Or tick **Show this Mac's screen over VNC instead** and give a display such as `:1`.
- **Graphics card:**
  - **The machine's own (std VGA):** QEMU's standard VGA, without acceleration.
  - **ATI Radeon 9800:** Quartz Extreme and OpenGL. Its settings:
    - **OpenGL:** `off` draws in software, `on` through the host's OpenGL exactly, `fast` through the host's OpenGL, fastest.
    - **Raster threads:** `0` picks a number automatically (half the host's cores, at most 8); `1` uses one thread.
    - **Engine thread:** leave it at `auto`.
  - **ATI Radeon 7000 (RV100):** a simpler card. Leave **AGP** ticked.
- **ROM:** the card's ROM file, from the build's folder.

<!-- screenshot: images/g5ob_tab_display.png -->

### Drives

Four positions, as on the real machine:

- **ATA-100 master and slave:** the CD/DVD drives. The master can also hold one hard disk.
- **SATA port A and B:** hard disks.

Tick **Boot** on the drive to start from.

- **New disk…** makes an empty hard disk image.
- A .dmg or .cue image works as a CD. A .dmg used as a hard disk is read-only: changes are thrown away when the machine quits.
- **Host drive…** gives a CD position the host's real optical drive. Discs can be changed while the machine runs.

<!-- screenshot: images/g5ob_tab_drives.png -->

### Network & sound

- **Network:** the default (user mode, also called slirp) works without any setup; the Mac reaches the internet and the host is `10.0.2.2`. On macOS, the vmnet modes put the Mac on your real network; they need your password at start.
- **Port forwarding:** for example host 8080 to guest 80, to reach a server running in the Mac. Default network mode only. On macOS, host ports below 1024 need your password at start.
- **Sound interface:** the backend for the Mac's built-in sound (CoreAudio on macOS, DirectSound on Windows).
- **USB:**
  - **USB audio device (microphone input):** a USB sound device with output and microphone input.
  - **USB tablet (absolute pointer):** the pointer follows the host's pointer exactly, without having to click into the window.
- **CD audio out:** audio CDs play through the sound interface.
- **MIDI:** network MIDI between the Mac and the host. In Mac OS X, open Audio MIDI Setup > Network and connect to host `10.0.2.2`, port 5004. On the host, start an RTP session: in Audio MIDI Setup on a Mac, with rtpMIDI on Windows.

<!-- screenshot: images/g5ob_tab_network.png -->

### Shared folder

A folder of the host, shared with the Mac.

- **Mac OS X volume (virtio-9p):** the folder appears in the Finder, read and write, with file types and resource forks. For Mac OS X 10.3 to 10.5: install **osx9p** from `osx9p-1.1.1.iso` in the build's folder (attach it as a CD).
- **Serve over FTP:** the folder is also served over FTP. In the Mac, connect to `ftp://10.0.2.2/` (`:2121` when port 21 is taken on the host). With a vmnet network, choose **All interfaces**, set a password, and use the host's own address.

### USB devices

Real USB devices of the host, passed through to the Mac while it runs. High-speed devices go on the USB 2.0 bus, others on a USB 1.1 bus.

- **macOS:** with any device ticked the machine starts with sudo and asks for your password. A device that is not plugged in at start is taken when it is plugged in, and goes back to macOS when the machine quits. Keyboards, mice and disks with a mounted volume are not offered.
- **Windows:** a device must be moved to Windows' WinUSB driver first. Press **Give to QEMU** and answer Windows' permission prompt. **Give back to Windows** returns it.

### Advanced

- **Boot into Open Firmware:** stop at the OpenBIOS prompt instead of starting the Mac.
- **Boot-device** and **Boot-args:** OpenBIOS's own variables, for example `-v` as boot-args for a verbose Mac OS X start. They are set in the NVRAM at every start; an empty field keeps what the NVRAM holds.
- **Date and time:** empty uses the host's clock (UTC), `localtime` the host's local time, or a fixed start such as `2005-04-29T10:30:00`.
- **Additional command line arguments:** anything extra for QEMU.

## Installing Mac OS X

1. Make a machine with 2 CPUs, 2 GB of memory and the Radeon 9800.
2. In **Drives**, press **New disk…** and make a hard disk of 20 GB or more on **SATA port A**. Put the install DVD image on the **ATA-100 master** and tick **Boot** on it.
3. Press **Start this Mac**. When the installer has started, open **Disk Utility** from the Utilities menu and erase the hard disk as "Mac OS Extended (Journaled)".
4. Install Mac OS X to the hard disk. When it is done, quit the machine.
5. In **Drives**, tick **Boot** on the hard disk and start again.

Then:

- Tick **USB tablet** for a pointer that follows the host's pointer.
- For the shared folder, attach `osx9p-1.1.1.iso`, install osx9p from it, and turn on **Mac OS X volume** on the Shared folder tab.
- Raise the CPUs for Tiger and Leopard if you like.

## Starting without the launcher

The launcher writes a `run.command` file (on Windows, `run.bat`) into each machine's folder with the exact command line. You can start the machine from that file, or copy the command to run QEMU yourself.

## Known issues

- Mac OS X 10.3 uses at most 2 CPUs.
- Mac OS X 10.5 locks up with more than about 16 CPUs.

[Back to all guides](../)
