---
layout: page
title: Basilisk II
---

*System 7 to Mac OS 8.1 on Basilisk II (macemu-cat7, branch usb-passthrough), with its settings app, on macOS and Windows hosts.*

## Introduction

Basilisk II runs 68k Mac OS on your computer as a Macintosh IIci or Quadra 900. It starts quickly and is the easiest way to run System 7 and Mac OS 8. This build adds to the usual Basilisk II:

- **Audio input**, with a gain setting
- **MIDI** on a serial port (macOS)
- **Host printing:** the Mac prints on the host's printers or saves PDFs
- **SCSI disk images** and SCSI CD-ROM drives, which it can start from
- correct file dates in the **shared folder**
- a new **settings app**
- on macOS, **vmnet** networking (shared, host-only and bridged)

It runs System 7 to Mac OS 8.1. For a particular 68k Mac model, or for A/UX, use the [QEMU 68k Macs](qemu-m68k.html) build.

## What you need

- **The build**, from the [Basilisk II releases](https://github.com/cat7/macemu-cat7/releases?q=basiliskii&expanded=true):
  - `BasiliskII-macOS-universal_<date>.zip`: macOS 10.13 or later on Intel (with JIT), macOS 11 or later on Apple silicon.
  - `BasiliskII-Windows_<date>.zip`: Windows, 32-bit build with JIT.
- **A ROM file** (not included): the ROM image of a 32-bit clean 68k Mac, such as a Mac IIci or a Quadra.
- **The system software** as disk images: install floppies or an install CD, or a disk image with the system already installed.

Both zips also contain `Host Printer.img`, a floppy image with the Host Printer driver.

## Installation

### macOS

1. Unzip the download. It holds `BasiliskII.app` and `Basilisk II Settings.app`. Move them to Applications or anywhere else.
2. The apps aren't notarized, so macOS blocks them the first time:
   - **macOS 15 and later:** double-click the app and click **Done**. In **System Settings → Privacy & Security**, click **Open Anyway** next to the message about Basilisk II.
   - **macOS 14 and earlier:** Control-click the app, choose **Open**, and click **Open** again.
   - Do the same for the settings app.
3. If macOS says the app "is damaged", remove the quarantine flag in Terminal:

   ```
   xattr -dr com.apple.quarantine "/Applications/BasiliskII.app" "/Applications/Basilisk II Settings.app"
   ```

### Windows

1. Unzip the download to a folder of its own. Keep everything in it together.
2. `BasiliskIIPrefs.exe` is the settings app, and `BasiliskII.exe` the emulator.

<!-- screenshot: images/basiliskii_settings.png, the settings app -->

## The settings app

Open **Basilisk II Settings** (`BasiliskIIPrefs.exe` on Windows). **Save** stores the settings; **Start** saves them and starts Basilisk II.

### Volumes

The disks Basilisk II uses.

- **Add…** adds a disk or CD image; **Create…** makes a new empty disk image of a size you choose.
- **CD-ROM:** tick it for a CD image.
- **SCSI:** tick it to put a disk or CD on the emulated SCSI bus, with an **ID**. Whole-disk SCSI images can be used, and the Mac can start from them.
- **Startup → Boot From:** **Any**, **CD-ROM**, or a particular SCSI disk.
- **CD-ROM:** the host's CD drive (**Add to Volumes**), and whether new removable media are detected.
- **Shared Folder:** a folder of the host that appears on the Mac's desktop as a disk, with its **File Name Encoding**.

### Floppy Disks

Floppy images. The Mac starts up from the first floppy in the list: drag a floppy to the top to start from it.

### Display & Sound

- **Display:** **Window** or **Full Screen**, the screen **Size**, and the **Refresh Rate**.
- **Scaling:** magnify the window by 1.5 to 4 times, by whole numbers only, with or without smoothing.
- **Renderer:** **Automatic**, or a particular one (Software, OpenGL, Metal on macOS, Vulkan).
- **Sound:** turn the output on or off, set the **Buffer** (larger buffers drop out less, smaller ones have less delay), and **Input Boost** for the microphone.

### Keyboard & Mouse

- **Keyboard Type**, raw keycodes, and **Swap Option and Command keys**.
- **Hotkeys:** the modifier keys for Basilisk II's own shortcuts.
- **Mouse:** what the mouse wheel does, whether the mouse is captured at startup, and the hardware mouse cursor.

### Serial & Network

- **Modem Port** and **Printer Port:** a host serial port, a file, or (on macOS) **MIDI** with a MIDI output and input.
- **Host Printer:** **Off**, the host's default printer, a particular printer, or **Save as PDF** with a folder.
- **Network:** the interface: **NAT (slirp)** works without setup. On macOS, the vmnet modes put the Mac on your real network; they need administrator rights. With NAT, **Port Forwarding** reaches servers in the Mac.
- **UDP Tunnel:** connects several emulators, for example for AppleTalk.

### System

- **Model:**
  - **Mac IIci (Mac OS 7.x):** for System 7. System 7.1 crashes at startup with the Quadra 900 model.
  - **Quadra 900 (Mac OS 8.x):** for Mac OS 8.
- **CPU:** 68020 or 68030 (with or without FPU), or 68040.
- **Memory:** 2 MB to 1 GB.
- **ROM File:** your ROM image.
- **Clock:** offsets for the Mac's date.
- **Behavior:** **Sleep when the Mac is idle** saves host CPU; **Ignore illegal memory accesses** helps some programs that crash otherwise.

### JIT Compiler

On Intel Macs and Windows: **Enable JIT compiler** makes Basilisk II much faster. Leave the other settings as they are unless a program misbehaves; then try turning off **Translate FPU instructions too**.

## Installing System 7.5.3 or Mac OS 8.1

1. In **System**, choose the model (Mac IIci for System 7, Quadra 900 for Mac OS 8), the 68040 CPU, 128 MB of memory, and your **ROM File**.
2. In **Volumes**, press **Create…** and make a disk of 500 MB or more.
3. Add the install media:
   - from floppy images: put the boot floppy first in **Floppy Disks**, followed by the others;
   - from a CD image: add it in **Volumes**, tick **CD-ROM**, and set **Boot From** to **CD-ROM**.
4. Press **Start**. When the Mac asks whether to initialize the new disk, initialize it.
5. Run the installer and install to the new disk. Shut down when it is done.
6. Remove the install media, set **Boot From** back to **Any**, and start again.

## Printing

1. In **Serial & Network**, set **Host Printer → Print on** to a printer or to **Save as PDF** with a folder.
2. Add `Host Printer.img` in **Volumes** (not as a floppy: the Mac ejects a floppy it can't start from), start the Mac, and copy **Host Printer** into the System Folder's Extensions folder. **Host Printer GX** is the same driver for QuickDraw GX.
3. Choose **Host Printer** in the Chooser. Page Setup offers the host printer's paper sizes.

## Known issues

- On Apple silicon Macs, Basilisk II runs without JIT and is slower than on Intel Macs.
- MIDI works on macOS only.

[Back to all guides](../)
