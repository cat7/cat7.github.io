---
layout: page
title: QEMU Apple Network Server 700/200
---

*AIX 4.1.5, Mac OS 8.5 and Windows NT 4.0 on qemu-system-ppc (ANS-rom), with its launcher, on macOS and Windows hosts.*

## Introduction

This build emulates Apple's Network Server 700/200 (1996), a PowerPC server that ran IBM's AIX. It has one 200 MHz PowerPC 604e CPU, up to 512 MB of memory, three SCSI buses, Cirrus Logic 54M30 graphics, and the front panel with its LCD and keyswitch. It starts from the Network Server's own ROM, which you supply. Depending on the ROM version it runs:

| ROM | System |
|---|---|
| Network Server ROM 1.1.22 (production) | AIX 4.1.5 for the Network Server, with CDE |
| Network Server ROM 2.0 | Mac OS 8.5, from CD, with an ATI Rage 128 Pro |
| Network Server ROM 2.26NT | Windows NT 4.0 for PowerPC, with the included boot floppy |

Everything is set up and started from a launcher, "Qemu-system-ppc ANS GUI". Its main window shows the machine's front panel: the LCD, the keyswitch and the reset button.

<!-- screenshot: images/ans_front_panel.png, the launcher with the front panel -->

## What you need

- **The build**, from the [ANS-rom releases](https://github.com/cat7/ANS-rom/releases):
  - `qemu-system-ppc-ANS-macOS-universal.zip` for macOS 26 (Tahoe) or later, on Apple silicon or Intel.
  - `qemu-system-ppc-ANS-Windows-x64.zip` for 64-bit Windows 10 and 11.
- **The Network Server ROM** (not included), 4 MB:
  - for AIX: version 1.1.22 (1995-08-21, checksum 962F6C13);
  - for Mac OS: version 2.0 (1998-01-14, checksum 49B2BE8F);
  - for Windows NT: version 2.26NT.
- **For AIX:** the AIX 4.1.5 for Apple Network Server install CD, as an ISO image.
- **For Mac OS:** the Mac ROM of an ATI Rage 128 Pro card (for example `ati_rage128pro_136_agp.rom`), and a Mac OS 8.5 CD image with its partition map. An image of the bare HFS volume doesn't start.
- **For Windows NT:** a Windows NT 4.0 CD image with the PowerPC files.

The build includes `nt-boot-floppy.img`, the Windows NT boot floppy. It holds the hardware layer (HAL), ADB driver and ARC firmware from [powermac-nt-hal](https://github.com/cat7/nt-boot-floppy); nothing of Microsoft's is on it.

## Installation

### macOS

1. Unzip the download and move the folder to Applications (or anywhere else). Keep everything in it together, and put your ROM files in it.
2. Run **RunMeFirst** once. It removes the download quarantine so the emulator can start. If macOS refuses to open RunMeFirst itself, go to System Settings > Privacy & Security and press "Open Anyway".
3. Open **Qemu-system-ppc ANS GUI**.

### Windows

1. Unzip the download to a folder such as `C:\qemu-ANS`, and put your ROM files in it.
2. Start **Qemu-system-ppc ANS GUI.exe**. Windows SmartScreen may warn about an unknown publisher; choose "More info" > "Run anyway".

## Making a machine

Press **New machine…** and give it a name. Each machine gets its own folder inside `Machines`, next to the launcher, holding its settings and its NVRAM. Make a separate machine for each system: a machine set up for Windows NT no longer starts AIX or Mac OS.

Select the machine and press **Edit…** (or double-click it) to change its settings. The tabs are described below.

### Machine

- **ROM:** the Network Server ROM for the system you want.
- **Memory (MB):** 16 to 512.
- **Key at power-on:** **Service**, **Unlocked** or **Locked**, the front keyswitch. AIX is installed with the key at Service.
- **Power supplies:** how many power supplies the machine reports.
- **Clock:** **From 1970 (AIX)** or **From 1904 (Mac OS, Windows NT)**.
- **Start date:** empty for today, or a fixed date.
- **NVRAM file:** Open Firmware's settings, kept in the machine folder. **New blank NVRAM…** starts it fresh.

### Display

- **Video card:** **Built-in Cirrus 54M30 (AIX)**, or **ATI Rage 128 Pro (Mac OS)** with its **Card ROM**.
- **Display:** the window type. `none` shows no window; the front panel and the serial ports still work.
- **Swap Option and Command** (with `cocoa` on macOS).

### Drives

SCSI disks and CDs on the internal buses 0 and 1 and the external bus, with their IDs. CDs are read-only.

- **AIX** installs from the Install CD on internal bus 0, ID 0, onto a disk on ID 2.
- **Mac OS** starts from a Mac OS CD on internal bus 0 or 1, or on the external bus.
- **Create new disk image…** makes an empty disk. **For: Windows NT (partitioned)** makes a disk with the 32 MB system partition NT needs, which NT's Setup can't make on this machine.
- **Floppy:** a 1.44 MB image, such as the Windows NT boot floppy.

### Serial ports

Serial ports A and B as telnet servers. Connect with `telnet 127.0.0.1 PORT`. AIX on a serial console talks on port B. Open Firmware talks on port A after `setenv output-device ttya` and `setenv input-device ttya`.

### Network

- **Connection:** the default (user mode, also called slirp) works without any setup. On macOS, vmnet needs the administrator password, so the machine starts in Terminal.
- **Ethernet address** of the built-in MACE Ethernet.
- **Port forwarding:** from 127.0.0.1 on this computer. 2323 → 23 is telnet into AIX.

### Advanced

- **Additional command line arguments:** added at the end, for example `-monitor stdio`.

## The front panel

While a machine runs, the main window shows:

- the **LCD**, with the power-on self test, Open Firmware's messages and AIX's boot progress codes;
- the **Key**, which can be turned while the machine runs;
- **Reset**, the reset button;
- for Windows NT, buttons that type Open Firmware's commands, and **Ctrl+Alt+Del** for the logon keys.

## Installing AIX 4.1.5

1. Make a machine with ROM 1.1.22, 512 MB, the key at **Service** and a blank NVRAM. Leave the video card at the built-in 54M30.
2. In **Drives**, put the AIX Install CD on internal bus 0, ID 0. Press **Create new disk image…** and make a disk of 2 GB or more on ID 2.
3. Start the machine, and connect to serial port B with telnet.
4. At "Please define the System Console", type `2` and Return in the telnet window. That makes serial port B the console.
5. Choose English, then **Change/Show Installation Settings**: New and Complete Overwrite on `hdisk0`, and start the installation.
6. When the installer asks you to turn the key to Normal, press Return. AIX restarts; quit the machine.
7. Set the key to **Unlocked**, remove the CD, and start again. Log in as `root`; a fresh install has no password.

Afterwards:

- **Console on the screen:** `chcons /dev/lft0` and a restart move the console to the screen and the keyboard.
- **Network:** `mktcpip -h ans700 -a 10.0.2.15 -m 255.255.255.0 -i en0 -g 10.0.2.2`. With port forwarding 2323 → 23, `telnet 127.0.0.1 2323` reaches AIX.
- **CDE:** CDE, the X server and Motif are on the install CD but not in the base install. Attach the CD again and, as root:

  ```
  mkdir -p /cdrom
  mount -v cdrfs -o ro /dev/cd0 /cdrom
  installp -acgXd /cdrom/usr/sys/inst.images \
    X11.base X11.Dt X11.apps X11.fnt X11.motif X11.loc.en_US X11.msg.en_US
  ```

  The 54M30 starts at 640 × 480, where CDE's front panel doesn't fit. For 1024 × 768: `chdev -l gda0 -a GenericVGA=1024x768@60Hz -P`, then `shutdown -Fr`.
- **Shut down** with `shutdown -F`. The machine turns itself off.

## Mac OS 8.5

1. Make a machine with ROM 2.0, and **Clock** set to **From 1904**.
2. On the **Display** tab, set **Video card** to **ATI Rage 128 Pro (Mac OS)** and choose the card's ROM.
3. In **Drives**, put the Mac OS 8.5 CD image on internal bus 0 or 1.
4. Start the machine. Mac OS starts from the CD to the Finder in about a minute.

Installing Mac OS on a disk is untested.

## Windows NT 4.0

1. Make a machine with ROM 2.26NT, 64 MB, and **Clock** set to **From 1904**.
2. In **Drives**, put the NT CD on internal bus 0, ID 0, and choose `nt-boot-floppy.img` as the floppy. Press **Create new disk image…** with **For: Windows NT (partitioned)**; it goes on internal bus 1, ID 0.
3. Start the machine. At the `0 >` prompt, use the front panel's Windows NT buttons:
   1. **Configure firmware**, once per machine. Open Firmware switches to little-endian mode and resets.
   2. **Install from CD**. At Setup's mass-storage screen press S, choose Other and the ADB/OEM-disk driver; the list must then show the SCSI controller and that driver. Install into the large partition and keep its FAT file system; don't delete or create partitions.
   3. **Start NT**, for every later start.
4. **Ctrl+Alt+Del** on the front panel sends the logon keys.

## Known issues

- One CPU.
- Mac OS: only 8.5 starting from CD is tested.
- Windows NT: no network driver, and only the built-in 54M30 graphics. About one start in four of the installed system hangs in Open Firmware before NT; start it again.

[Back to all guides](../)
