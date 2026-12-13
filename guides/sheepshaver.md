---
layout: page
title: SheepShaver
---

*Classic Mac OS on SheepShaver (macemu-cat7, branch usb-passthrough), with its settings app, on macOS and Windows hosts.*

## Introduction

SheepShaver runs PowerPC Mac OS on your computer without emulating a particular Mac model. It starts quickly and is the easiest way to run classic Mac OS. This build adds to the usual SheepShaver:

- **Mac OS 9.1 and 9.2**, besides 7.5.2 to 9.0.4
- **USB pass-through:** host USB devices appear in Mac OS 8.6 to 9.2
- **Audio input**, audio CDs, and **MIDI** on a serial port (OMS works)
- **QuickDraw 3D / RAVE** acceleration on the host's GPU
- **Host printing:** the Mac prints on the host's printers or saves PDFs
- **SCSI disk images**, so Drive Setup can initialize disks
- a new **settings app**
- on macOS, **vmnet** networking (shared, host-only and bridged)

It runs Mac OS 7.5.2 to 9.2. For Mac OS X, use one of the [QEMU PowerPC builds](../).

## What you need

- **The build**, from the [SheepShaver releases](https://github.com/cat7/macemu-cat7/releases?q=sheepshaver&expanded=true):
  - `SheepShaver-macOS-universal_<date>.zip`: macOS 10.13 or later on Intel (with JIT), macOS 11 or later on Apple silicon.
  - `SheepShaver-Windows_<date>.zip`: Windows, 32-bit build with JIT.
- **A ROM file** (not included): a Power Mac ROM image, either the "Mac OS ROM" file of a New World system (Mac OS 8.6 to 9.2) or a 4 MB Old World ROM.
- **Mac OS** as an install CD image, or a disk image with Mac OS already installed.

Both zips also contain:

- `SheepShaver-USB-RAVE-Utilities.iso`: a CD image with the SheepShaver RAVE extension (QuickDraw 3D acceleration) and USB Adapter Card Support 1.4.6, which USB pass-through needs.
- `Host Printer.img`: a disk image with the Host Printer driver.

## Installation

### macOS

1. Unzip the download. It holds `SheepShaver.app` and `SheepShaver Settings.app`. Move them to Applications or anywhere else.
2. The apps aren't notarized, so macOS blocks them the first time:
   - **macOS 15 and later:** double-click the app and click **Done**. In **System Settings → Privacy & Security**, click **Open Anyway** next to the message about SheepShaver.
   - **macOS 14 and earlier:** Control-click the app, choose **Open**, and click **Open** again.
   - Do the same for the settings app.
3. If macOS says the app "is damaged", remove the quarantine flag in Terminal:

   ```
   xattr -dr com.apple.quarantine "/Applications/SheepShaver.app" "/Applications/SheepShaver Settings.app"
   ```

### Windows

1. Unzip the download to a folder of its own. Keep everything in it together.
2. `SheepShaverPrefs.exe` is the settings app, and `SheepShaver.exe` the emulator.

<!-- screenshot: images/sheepshaver_settings.png, the settings app -->

## The settings app

Open **SheepShaver Settings** (`SheepShaverPrefs.exe` on Windows). **Save** stores the settings; **Start** saves them and starts SheepShaver.

### Volumes

The disks SheepShaver uses.

- **Add…** adds a disk or CD image; **Create…** makes a new empty disk image of a size you choose.
- **CD-ROM:** tick it for a CD image.
- **SCSI:** tick it to put a disk on the emulated SCSI bus, with an **ID**. Drive Setup can then initialize it, and whole-disk SCSI images can be used.
- **Startup → Boot From:** **Any**, **CD-ROM**, or a particular SCSI disk.
- **CD-ROM:** the host's CD drive (**Add to Volumes**), and whether new removable media are detected.
- **Shared Folder:** a folder of the host that appears on the Mac's desktop as a disk, with its **File Name Encoding**.

### Floppy Disks

Floppy images that are inserted at startup.

### Display & Sound

- **Display:** **Window** or **Full Screen**, the screen **Size**, and the **Refresh Rate**.
- **Scaling:** magnify the window by 1.5 to 4 times, by whole numbers only, with or without smoothing.
- **Acceleration:** **QuickDraw acceleration**, and QuickDraw 3D through the RAVE extension.
- **Renderer:** **Automatic**, or a particular one (Software, OpenGL, Metal on macOS, Vulkan).
- **Sound:** turn the output on or off, set the **Buffer** (larger buffers drop out less, smaller ones have less delay), and **Input Boost** for the microphone.

### Keyboard & Mouse

- **Keyboard Type**, raw keycodes, and **Swap Option and Command keys**.
- **Hotkeys:** the modifier keys for SheepShaver's own shortcuts.
- **Mouse:** what the mouse wheel does, whether the mouse is captured at startup, and the hardware mouse cursor.

### Serial & Network

- **Modem Port** and **Printer Port:** a host serial port, a file, or **MIDI** with a MIDI output and input.
- **Host Printer:** **Off**, the host's default printer, a particular printer, or **Save as PDF** with a folder.
- **Network:** the interface: **NAT (slirp)** works without setup. On macOS, the vmnet modes put the Mac on your real network; they need administrator rights. With NAT, **Port Forwarding** reaches servers in the Mac.
- **UDP Tunnel:** connects several emulators, for example for AppleTalk.

### System

- **Memory:** 16 MB to 1 GB.
- **ROM File:** your ROM image.
- **CPU Clock:** 0 picks the speed automatically.
- **Clock:** offsets for the Mac's date.
- **Behavior:** **Sleep when the Mac is idle** saves host CPU; **Ignore illegal memory accesses** and **Ignore illegal instructions** help some programs that crash otherwise.

### USB

**Pass USB devices through to Mac OS (experimental)**, then tick the devices to pass. Mac OS needs USB 1.4 or later; install USB Adapter Card Support 1.4.6 from `SheepShaver-USB-RAVE-Utilities.iso`.

- **macOS:** the ticked devices are taken from macOS while SheepShaver runs (it asks for an administrator password) and given back when it quits. Keyboards, mice, mounted disks and HID-only devices can't be passed through.
- **Windows:** the ticked devices are moved to Windows' WinUSB driver when SheepShaver starts (Windows asks for permission). **Give back to Windows** returns the selected one. This needs `winusb-switch.exe` next to the settings app.

## Installing Mac OS 9.2

1. In **System**, set **Memory** to 512 MB and choose your **ROM File**.
2. In **Volumes**, press **Create…** and make a disk of 2 GB or more. Tick **SCSI** for it.
3. Press **Add…** and add the Mac OS 9.2 CD image. Tick **CD-ROM** for it, and set **Boot From** to **CD-ROM**.
4. Press **Start**. When Mac OS has started from the CD, open **Drive Setup** from the CD's Utilities folder and initialize the new disk.
5. Run **Mac OS Install** and install to the new disk. Shut down when it is done.
6. Set **Boot From** back to **Any** and start again.

Then, for QuickDraw 3D acceleration and USB, add `SheepShaver-USB-RAVE-Utilities.iso` as a CD and install the RAVE extension and USB Adapter Card Support from it.

## Printing

1. In **Serial & Network**, set **Host Printer → Print on** to a printer or to **Save as PDF** with a folder.
2. Add `Host Printer.img` in **Volumes** (not as a floppy), start the Mac, and copy **Host Printer** into the System Folder's Extensions folder. **Host Printer GX** is the same driver for QuickDraw GX.
3. Choose **Host Printer** in the Chooser. Page Setup offers the host printer's paper sizes.

## Known issues

- On Apple silicon Macs, SheepShaver runs without JIT and is slower than on Intel Macs.
- Mac OS 8.6 with a New World ROM finds no sound input device yet.
- USB pass-through is experimental.

[Back to all guides](../)
