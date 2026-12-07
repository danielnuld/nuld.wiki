# Installation

**English** · [Español](Installation-es) · [Português](Installation-pt)

## What is in the release zip

The [release zip](https://github.com/danielnuld/nuld/releases/latest) (`NULD-vX.zip`, built by
[`tools/make_release.py`](https://github.com/danielnuld/nuld/blob/master/tools/make_release.py)) contains:

| Path | What it is |
|---|---|
| `launcher.elf` | NULD itself |
| `neutrino/` | Neutrino (the official dev build) with NULD's `neutrino.elf`, `modules/ee_core.elf`, `modules/raagent.irx` and `modules/udpfs_fhi.irx` on top |
| `DVD/`, `CD/` | empty folders for your ISOs |
| `server/` | the home game server: `nuld_catalog.py`, `nuld_hash`, `udpfs_server.py`, systemd units, `README.txt` (see [Home server](Home-Server)); it goes to the server, not the USB |
| `tools/covers.py` | turns your own images into covers (see [Covers and art](Covers-and-Art)) |
| `QUICKSTART.txt`, `LICENSE` | |

## The USB drive

Copy `launcher.elf`, `neutrino/`, `DVD/` and `CD/` to the root of a FAT32 or exFAT USB drive. FAT32 cannot hold
files over 4 GB: use exFAT for big ISOs.

```
USB root
├── launcher.elf
├── neutrino/     the loader, with NULD's in-game menu and achievements agent
├── DVD/          PS2 DVD ISOs
├── CD/           PS2 CD ISOs
├── POPS/         PS1 games (POPStarter .VCD), optional
├── APPS/         homebrew .ELF files, optional
├── ART/          OPL-style cover art, optional
├── covers/       written by NULD: the covers it downloads or converts
├── VMC/          written by NULD: virtual memory cards of the games on this drive
├── nuld/         written by NULD: config.ini, juegos.ini, estado.ini, ra/, themes/
└── launcher.txt  written by NULD: the log
```

- **PS2 games**: `.iso` files in `DVD/` (CD games in `CD/`). NULD reads each ISO's serial from its `SYSTEM.CNF`, or
  from an OPL-style name (`SLUS_209.46.God of War.iso`). An ISO with neither is skipped.
- **PS1 games**: POPStarter `.VCD` files in `POPS/`, together with `POPSTARTER.ELF` and `POPS_IOX.PAK` (yours to
  provide). PS1 games only work with NULD on a USB drive.
- **Apps**: a loose `.elf` in `APPS/`, or a folder in `APPS/` with a `title.cfg` holding `title=` and `boot=` lines
  (OPL's layout).

Up to 1024 entries are listed.

## First boot

1. On the PS2, start `mass0:/launcher.elf` from uLaunchELF or FreeMcBoot.
2. NULD writes `mass0:/nuld/config.ini` with every setting, commented, and the **setup wizard** opens by itself.
   START reopens it any time later. Its rows:
   - **Language**: Español, English, Português.
   - **Theme**: shown at once behind the panel.
   - **Games from**: checkboxes for USB, HDD, MX4SIO, ILINK, MMCE, UDPBD, UDPFS.
   - **Memory card**: per-game virtual, shared virtual, or physical.
   - **Video**: native, 480p or 1080i for the games.
   - **Network**: DHCP, or the fixed IP already written in `config.ini` (the wizard cannot type an IP; edit
     `[red] ip` for that).
   - **Boot stub on**: the memory card (MC1 or MC2) that gets `BOOT/NULD.ELF`.
   - **FreeMcBoot**: how FreeMcBoot 1.966 starts NULD (see below).
   - **Save**.
3. Left / right change a row, X toggles a source checkbox, circle or START closes without saving. Saving applies
   language, theme, memory card and video at once; NULD only restarts when the game sources or the network changed.
4. Pick a game and press X.

The [setup video](https://youtu.be/eqTNBGMIEXo) walks through the whole thing.

## FreeMcBoot autoboot and the way back from a game

NULD installs a small boot stub, `BOOT/NULD.ELF`, on a memory card (one that already has a `BOOT/` folder, else the
first card found). The stub brings up the USB and runs `mass0:/launcher.elf`; without the USB it says so and keeps
retrying. See [`boot/boot.c`](https://github.com/danielnuld/nuld/blob/master/boot/boot.c).

The wizard's **FreeMcBoot** row edits `mc?:/SYS-CONF/FREEMCB.CNF` on the card so FreeMcBoot 1.966 starts
`mc?:/BOOT/NULD.ELF`:

- **Autoboot**,
- **a button** (R1, L1, R2, L2, Triangle, Circle, Square, Cross, Start or Select), or
- **an item in FMCB's menu** named NULD.

FMCB's other settings stay as they were, and the original file is kept as `FREEMCB.CNF.bak` (the first original is
the one kept). "No change" leaves the file alone.

With FMCB autobooting the stub, **Restart** in the [in-game menu](In-Game-Menu) reboots the console straight back
into NULD.

## Running from an MMCE instead of a USB

On an SD2PSX or MemCard PRO 2, copy the same files to the card's SD and start `mmce0:/launcher.elf` (point FMCB's
autoboot straight at it). Settings, covers, apps and Neutrino live on the card; a USB drive becomes an optional extra
game source. PS1 games still need NULD on a USB, and MX4SIO cannot be used alongside. The boot stub always starts
`mass0:/launcher.elf`, so for the way back from a game point FMCB at `mmce0:/launcher.elf` itself.

## Coming from ORBIT

Nothing to do by hand. On the first boot NULD:

- moves `orbit/` to `nuld/` (config.ini, per-game options, achievements data); if the drive cannot move it, it is
  used where it is;
- installs `BOOT/NULD.ELF` and keeps `BOOT/ORBIT.ELF` up to date where it exists, so an FMCB autoboot that points at
  the old name keeps working (the wizard can point it at the new one);
- keeps using `VMC/ORBIT.bin` as the shared virtual memory card where you have one.

ORBIT v1.1 can update itself to NULD ([Updates](Updates)). From older versions, copy `launcher.elf` **and**
`neutrino/` over the ones on your drive.

## Updating by hand

Copy `launcher.elf` **and** `neutrino/` from the zip over the ones on your drive. Your `nuld/` folder, covers and
virtual memory cards stay as they are.
