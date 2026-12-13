---
layout: page
title: QEMU Mac Pro (Intel, OpenCore)
---

*Intel Mac OS X 10.5 to 10.10 on qemu-system-x86_64 (MacPro-opencore), with its launcher, on macOS and Windows hosts.*

## Introduction

This build emulates an Intel Mac Pro, from the MacPro1,1 to the MacPro5,1. It starts through UEFI firmware (OVMF) and OpenCore, has an Apple SMC, and emulated ATI Radeon graphics cards that Mac OS X drives with its own drivers. Nothing has to be installed in the guest.

It runs Mac OS X 10.5 Leopard to 10.10 Yosemite.

- **ATI Radeon HD 5770** (Mac OS X 10.6 to 10.10): drawn on the host's GPU, through Metal on macOS and Vulkan on Windows. Quartz Extreme, Core Animation and OpenGL applications run accelerated, with Apple's own driver.
- **ATI Radeon X1900 XT** (Mac OS X 10.5 to 10.7).
- **Standard VGA:** any version, without acceleration.

Everything is set up and started from a launcher, "Qemu-system-x86_64 OpenCore GUI". It also makes the OpenCore boot disk for each machine. You don't need to write command lines or edit OpenCore's settings, but the launcher always shows the command it runs.

![Mac OS X 10.6 on a MacPro2,1 with the Radeon X1900 XT](images/macpro_snowleopard_x1900.png)

## What you need

- **The build**, from the [MacPro-opencore releases](https://github.com/cat7/MacPro-opencore/releases):
  - `qemu-system-x86_64-MacPro-opencore-macOS-universal.zip` for macOS 26 (Tahoe) or later, on Apple silicon or Intel.
  - `qemu-system-x86_64-MacPro-opencore-Windows-x64.zip` for 64-bit Windows 10 and 11.
- **The SMC key** (not included): a text file with the Mac's SMC key (OSK), one line of 64 characters. Mac OS X refuses to start without it.
- **A Mac OS X installer** as a disk image (.iso, .dmg, .cdr).

The build includes OVMF, OpenCore, and the option ROMs of the two Radeon cards.

On Apple silicon the Intel processor is emulated, so Mac OS X runs slower than on a real Mac Pro; graphics on the HD 5770 are drawn by the Mac's own GPU. On an Intel Mac, and on Windows with the Windows Hypervisor Platform turned on, the processor runs at nearly full speed.

## Installation

### macOS

1. Unzip the download and move the folder to Applications (or anywhere else). Keep everything in it together.
2. Run **RunMeFirst** once. It removes the download quarantine so the emulator can start. On macOS 15 and later, open System Settings > Privacy & Security, scroll down, and press **Open Anyway** for RunMeFirst.
3. Open **Qemu-system-x86_64 OpenCore GUI**.

### Windows

1. Unzip the download to a folder such as `C:\qemu-x86-opencore`.
2. For full speed, turn on the **Windows Hypervisor Platform** in "Turn Windows features on or off".
3. Start **Qemu-system-x86_64 OpenCore GUI.exe**. Windows SmartScreen may warn about an unknown publisher; choose "More info" > "Run anyway".

<!-- screenshot: images/macpro_launcher_main.png, the launcher's main window -->

## Making a machine

At the bottom of the main window, choose your **SMC key file**. The launcher reads the key each time a machine starts and stores it nowhere else.

Press **New machine…** and give it a name. Each machine gets its own folder inside `Machines`, next to the launcher, holding its settings, its UEFI NVRAM and its OpenCore boot disk. The launcher makes the boot disk again every time the machine is saved or started.

Select the machine and press **Edit…** (or double-click it) to change its settings. The tabs are described below.

### Machine

- **Mac model** and **System:** not every Mac Pro runs every system, as on the real machines:

  | System | Mac models |
  |---|---|
  | 10.5 Leopard | MacPro1,1 to MacPro4,1 |
  | 10.6 Snow Leopard, 10.7 Lion | MacPro1,1 to MacPro5,1 |
  | 10.8 Mountain Lion to 10.10 Yosemite | MacPro3,1 to MacPro5,1 |

  The later models need a later install disc: the MacPro3,1 needs 10.5.1 or later, the MacPro4,1 needs 10.5.6 or later, and the MacPro5,1 needs 10.6.4 or later. **Other (Linux, Windows)** is for systems that aren't Mac OS X.
- **Processors:** 1, 2, 4 or 8 (the MacPro1,1 takes at most 4).
- **Memory (MB):** up to 16 GB on the MacPro1,1 and 2,1, and up to 32 GB on the later models.
- **Acceleration:** `tcg` emulates the processor and works everywhere. `hvf` (on an Intel Mac) and `whpx` (on Windows) use the host's hypervisor and are much faster.

### Display

- **Display:** `cocoa` or `sdl` on macOS, `sdl` or `gtk` on Windows. Or tick **Show this Mac's screen over VNC instead** and give a display such as `:1`.
- **Graphics card:** **ATI Radeon HD 5770**, **ATI Radeon X1900 XT** or **Standard VGA**, as listed above.
- **Screen size at boot:** from 1024 × 768 to 1920 × 1200. Mac OS X can change it later in Displays.

### Drives

Five SATA ports, each for a hard disk or a CD/DVD image.

- **New disk…** makes an empty hard disk image.
- A .dmg or .cue image works as a CD. A .dmg used as a hard disk is read-only: changes are thrown away when the machine quits.
- **Host drive…** gives a CD position the host's real optical drive.

The OpenCore boot disk is made by the launcher and isn't listed here.

### Network

- **Network:** the default (user mode, also called slirp) works without any setup; the Mac reaches the internet and the host is `10.0.2.2`. On macOS, the vmnet modes put the Mac on your real network; they need your password at start.
- **Port forwarding:** for example host 8080 to guest 80, to reach a server running in the Mac. Default network mode only.

### Shared folder

**Serve over FTP:** the folder is served over FTP. In the Mac, connect to `ftp://10.0.2.2/` (default network mode). With a vmnet network, choose **All interfaces**, set a password, and use the host's own address.

### USB devices

- **USB tablet:** the pointer follows the host's pointer exactly, without having to click into the window. Off, the machine gets a USB mouse.
- **USB audio device:** a USB sound device with output and microphone input.
- **Host devices:** real USB devices of the host, passed through to the Mac while it runs.
  - **macOS:** with any device ticked the machine starts with sudo and asks for your password.
  - **Windows:** press **Give to QEMU** to move a device to Windows' WinUSB driver (Windows asks for permission); **Give back to Windows** returns it.

### Sound

- **Built-in audio:** the Mac Pro's sound output and line in.
- **Startup chime:** plays through the built-in audio when the Mac starts.

### Advanced

- **Show the boot picker at start:** OpenCore shows the disks to start from.
- **Verbose boot:** shows Mac OS X's startup messages instead of the Apple logo.
- **Write a serial log:** Mac OS X's kernel messages go to `serial.log` in the machine folder.
- **Extra kernel arguments:** added to the boot arguments.
- **Date and time:** empty uses the host's clock (UTC), `localtime` the host's local time, or a fixed start.

## Installing Mac OS X

1. Choose your **SMC key file** in the main window.
2. Make a machine. Choose the **Mac model** and **System**, 2 processors, 4 GB of memory and a graphics card that suits the system.
3. In **Drives**, press **New disk…** and make a hard disk of 40 GB or more on SATA port 1. Put the installer image on SATA port 2.
4. Press **Start this Mac**. When the installer has started, open **Disk Utility** from the Utilities menu and erase the hard disk as "Mac OS Extended (Journaled)".
5. Install Mac OS X to the hard disk. The Mac restarts by itself; OpenCore then starts it from the hard disk.
6. When the installation is done, quit the machine and remove the installer image.

## Starting without the launcher

The launcher writes a `run.command` file (on Windows, `run.bat`) into each machine's folder with the exact command line. It reads the SMC key from the key file when it runs.

[Back to all guides](../)
