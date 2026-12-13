---
layout: page
title: QEMU Power Mac G4 (OpenBIOS)
---

*Mac OS 9 and Mac OS X on qemu-system-ppc (branch G4-openbios), with its launcher, on macOS and Windows hosts.*

## Introduction

This build emulates a Power Mac G4 (QEMU's `mac99` machine) with up to 2 GB of memory, one or more G4 CPUs and an emulated ATI Rage 128 Pro or Radeon 9800 graphics card. It boots from OpenBIOS, a free Open Firmware that ships with the build, so no Apple ROM file is needed.

It runs:

- Mac OS 9.0.4 to 9.2
- Mac OS X 10.0 to 10.5 (Leopard)
- various PowerPC Linux distributions

Everything is set up and started from a launcher, "Qemu-system-ppc G4 Openbios GUI". You don't need to write command lines, but the launcher always shows the command it runs.

## What you need

- **The build**, from the [G4-openbios releases](https://github.com/cat7/qemu/releases?q=G4-openbios&expanded=true):
  - `qemu-system-ppc-G4-openbios-macOS-universal.zip` for macOS 26 (Tahoe) or later, on Apple silicon or Intel.
  - `qemu-system-ppc-G4-openbios-Windows-x64.zip` for 64-bit Windows 10 and 11.
- **Graphics card ROMs** (recommended, not included):
  - `ati_rage128pro_136_agp.rom` for Mac OS 9.
  - `ati_radeon_9800xt_123.rom` for Mac OS X 10.3 to 10.5.
  - Put them in the build's folder. Without them the machine uses QEMU's plain VGA display.
- **An install CD image** of Mac OS 9.0.4 to 9.2, Mac OS X 10.0 to 10.5 or a PowerPC Linux distribution (.iso, .toast, .cdr or .dmg). The launcher makes the empty hard disk for you.

## Installation

### macOS

1. Unzip the download and move the folder to Applications (or anywhere else). Keep everything in it together.
2. Run **RunMeFirst** once. It removes the download quarantine so the emulator can start. If macOS refuses to open RunMeFirst itself, go to System Settings > Privacy & Security and press "Open Anyway".
3. Open **Qemu-system-ppc G4 Openbios GUI**.

### Windows

1. Unzip the download to a folder such as `C:\qemu-G4-openbios`.
2. Start **Qemu-system-ppc G4 Openbios GUI.exe**. Windows SmartScreen may warn about an unknown publisher; choose "More info" > "Run anyway".

<!-- screenshot: images/g4ob_launcher_main.png, the launcher's main window -->

## Making a machine

Press **New machine…** and give it a name. Each machine gets its own folder inside `Machines`, next to the launcher, holding its settings and its NVRAM.

Select the machine and press **Edit…** (or double-click it) to change its settings. The tabs are described below.

### Machine

- **CPUs:** use at most 2 for Mac OS 9 up to Mac OS X 10.3, and up to 4 for 10.4 and 10.5. For more than 4 CPUs in OS X, tick the timer option below it; it avoids a boot stall in Tiger and a panic in Leopard.
- **Memory:** up to 2048 MB. 512 MB to 1 GB is plenty for Mac OS 9.
- **Via:** leave it at `pmu`. `cuda` works with one CPU only.
- **OpenBIOS:** the firmware file; leave it at `openbios-qemu.elf`.

<!-- screenshot: images/g4ob_tab_machine.png -->

### Display

- **Display:** `cocoa` or `sdl` on macOS, `sdl` or `gtk` on Windows. Or tick **Show this Mac's screen over VNC instead** and give a display such as `:1`.
- **Graphics card:**
  - **ATI Rage 128 Pro:** for Mac OS 9 (it also works in OS X).
  - **ATI Radeon 9800:** for Mac OS X 10.3 to 10.5 only, with Quartz Extreme. Its **OpenGL** setting: `off` is software rendering, `on` uses the host's OpenGL exactly, `fast` is faster. `metal` is for Apple silicon Macs only.
  - **None:** QEMU's standard VGA, without acceleration.

<!-- screenshot: images/g4ob_tab_display.png -->

### Drives

Four IDE positions. For each, choose a hard disk or CD image, and tick **Boot** on the one to start from.

- **New disk…** makes an empty hard disk image.
- A .dmg or .cue image works as a CD. A .dmg used as a hard disk is read-only: changes are thrown away when the machine quits.
- **Host drive…** gives a CD position the host's real optical drive. Discs can be changed while the machine runs.

<!-- screenshot: images/g4ob_tab_drives.png -->

### Network & sound

- **Network:** the default (user mode, also called slirp) works without any setup; the Mac reaches the internet and the host is `10.0.2.2`. On macOS, the vmnet modes put the Mac on your real network; they need your password at start.
- **Port forwarding:** for example host 8080 to guest 80, to reach a server running in the Mac. Default network mode only.
- **Sound interface:** the backend for the Mac's built-in sound (CoreAudio on macOS, DirectSound on Windows).
- **USB:**
  - **USB audio device (microphone input):** a USB sound device with output and microphone input.
  - **USB tablet (absolute pointer):** for Mac OS X. The pointer follows the host's pointer exactly, without having to click into the window.
  - **Virtio tablet (absolute pointer, Mac OS 9):** the same for Mac OS 9, through a driver the machine loads at startup. Not with the Radeon 9800.
- **CD audio out:** audio CDs play through the sound interface.

<!-- screenshot: images/g4ob_tab_network.png -->

### Shared folder

A folder of the host, shared with the Mac.

- **Mac OS volume (virtio-9p):** the folder appears on the Mac's desktop as a disk, read and write, with file types and resource forks.
  - Mac OS 8.6 to 9.2: tick **Load the Mac OS 9 driver at startup**. Not with the Radeon 9800.
  - Mac OS X 10.4 and 10.5: install **osx9p** from `osx9p-1.1.1.iso` in the build's folder (attach it as a CD).
- **Serve over FTP:** the folder is also served over FTP. In the Mac, connect to `ftp://10.0.2.2/` (default network mode).

![Mac OS 9.2 with the shared folder ("Host") on the desktop](images/g4ob_os92_desktop.png)

### MIDI

Connects the Mac's modem port to the host's MIDI devices. **Output** plays what the Mac sends, **Input** sends to the Mac. In Mac OS 9, set up OMS with a MIDI interface on the modem port.

### USB devices

Real USB devices of the host, passed through to the Mac while it runs. High-speed devices go on the USB 2.0 bus, others on a USB 1.1 bus.

- **macOS:** with any device ticked the machine starts with sudo and asks for your password.
- **Windows:** a device must be moved to Windows' WinUSB driver first. Press **Give to QEMU** and answer Windows' permission prompt. **Give back to Windows** returns it.

### Advanced

- **Boot into Open Firmware:** stop at the OpenBIOS prompt instead of starting the Mac.
- **Do not load vga driver:** required with the ATI Rage 128 Pro.
- **Boot-device** and **Boot-args:** OpenBIOS's own variables, for example `-v` as boot-args for a verbose Mac OS X start.
- **Date and time:** empty uses the host's clock (UTC), `localtime` the host's local time, or a fixed start such as `2005-04-29T10:30:00`.
- **Additional command line arguments:** anything extra for QEMU.

These settings are written into the machine's NVRAM every time you press Start.

## Installing Mac OS 9.2

1. Make a machine with 1 or 2 CPUs and 512 MB or more of memory, and the Rage 128 Pro graphics card.
2. In **Drives**, press **New disk…** and make a hard disk of 2 GB or more. Put the Mac OS 9.2 CD image in a CD position and tick **Boot** on the CD.
3. Press **Start this Mac**. When the installer CD has started, open **Drive Setup** from the CD's Utilities folder and initialize the hard disk.
4. Run **Mac OS Install** and install to the hard disk. Shut down when it is done.
5. In **Drives**, tick **Boot** on the hard disk and start again.

For the pointer to follow the host's pointer, tick **Virtio tablet** on the Network & sound tab.

## Installing Mac OS X

The same steps, with these differences:

- Use the Radeon 9800 for 10.3 to 10.5 if you want Quartz Extreme, or the Rage 128 Pro otherwise.
- Use **Disk Utility** from the installer's Utilities menu to erase the hard disk as "Mac OS Extended (Journaled)".
- Up to 4 CPUs for 10.4 and 10.5.
- Tick **USB tablet** for a pointer that follows the host's pointer.
- For the shared folder, attach `osx9p-1.1.1.iso` after installing and install osx9p from it.

## Starting without the launcher

The launcher writes a `run.command` file (on Windows, `run.bat`) into each machine's folder with the exact command line. You can start the machine from that file, or copy the command to run QEMU yourself.

## Known issues

- The Virtio tablet and the Mac OS 9 shared folder driver don't work with the Radeon 9800; use the Rage 128 Pro for Mac OS 9.
- Mac OS 9 can use the onboard sound for output only; for input, use the USB audio device.

[Back to all guides](../)
