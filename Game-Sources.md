# Game sources

**English** · [Español](Game-Sources-es) · [Português](Game-Sources-pt)

NULD looks for PS2 ISOs in the `DVD/` and `CD/` folders of every source listed in `[juegos] origen`
(comma-separated), or ticked in the setup wizard's **Games from** row. Settings, covers, Neutrino, POPS and APPS
always stay on the device NULD starts from.

```ini
[juegos]
origen = usb, hdd, udpfs
```

SELECT shows each source's status: how many games it found, or why it failed. The first source that did not come up
is also shown in a notice after the loading screen.

The drivers and mount points are in [`src/sources.c`](https://github.com/danielnuld/nuld/blob/master/src/sources.c).

| Key | Source | Notes |
|---|---|---|
| `usb` | USB drive (`mass0:`) | FAT32 or exFAT. The default |
| `hdd` | Internal hard disk | An exFAT/FAT disk, or an APA disk with HD Loader partitions |
| `mx4sio` | MX4SIO (SD card on the memory card port) | Not together with `mmce` |
| `ilink` | iLink (FireWire) disk | |
| `mmce` | MMCE: SD2PSX, MemCard PRO 2 (`mmce0:` and `mmce1:`) | Not together with `mx4sio` |
| `udpbd` | UDPBD block device over the network | Needs a fixed IP in `[red] ip` |
| `udpfs` | udpfs over the network | With `[juegos] servidor`: NULD's catalog. Without: any udpfs server, fixed IP needed |

## USB

The drive NULD starts from. When NULD runs from an MMCE, `usb` makes a USB drive an extra game source.

## Internal HDD

`hdd` loads the ATA driver and mounts the disk as `ata0:` when it has a FAT/exFAT partition, with `DVD/` and `CD/`
folders like the USB. If there is none, NULD checks for an APA disk and lists its **HD Loader** partitions instead
(main partitions of type `0x1337`). HD Loader games:

- are started without Neutrino's quick boot (`-bsd=ata -bsdfs=hdl`);
- can only use the physical memory card (HD Loader is read-only);
- have no achievements (there is no ISO file to hash).

## MX4SIO and MMCE

Both sit on the SIO2 of slot 2, so they do not go together: with both in `origen`, NULD uses MX4SIO. With NULD
itself running from an MMCE, MX4SIO is not available.

Any MMCE (MemCard PRO 2, SD2PSX) gets the game's ID on every launch, whatever the game's source, and switches to that
game's own card. A game stored on the MMCE uses the MMCE's own per-game card instead of a NULD virtual card. To save
on the MMCE instead of the USB's virtual card, set the game's memory card to `fisica` (triangle, or
`[memorycard] modo = fisica` for every game). See [Memory cards](Memory-Cards).

## iLink

Loads `iLinkman` and `IEEE1394_bd_mini` and mounts the disk as `ilink0:`.

## UDPBD

Uses Neutrino's `smap`, `ministack` and `udpbd` modules from `neutrino/modules`. Neutrino's network stack has no
DHCP, so UDPBD needs a fixed IP in `[red] ip`; NULD keeps the IP in Neutrino's `bsd-udpbd.toml` equal to it. While
UDPBD holds the network adapter, the launcher's own network (covers, achievements, updates) is not available.

## udpfs and the home server

Two ways:

- **With NULD's catalog** (`[juegos] servidor = <server IP>`): the games are listed from the server's catalog over
  HTTP, so they show up instantly and keep covers, achievements and save icons. Their virtual memory cards live on the
  server. Apps on the server are listed too. Setup: [Home server](Home-Server).
- **Without a catalog** (`servidor` empty): any udpfs server on the network (Server2PS2...) is mounted as `udpfs:`
  and its `DVD/` and `CD/` folders are listed like any other source. It needs a fixed IP in `[red] ip`, and there are
  no online covers or achievements.

Use a cable on both ends: udpfs does not survive WiFi packet loss. Since v1.2.13, a game on a udpfs server tries to
find the server again (for up to about a minute) after a lost link; the release notes say this was not yet tested on
a console.

## Discs, PS1 games and apps

These are not `origen` sources; they are always listed:

- **The disc in the drive**: the first entry. PS2 discs start through the BIOS (`rom0:PS2LOGO`), PS1 discs through
  `rom0:PS1DRV`.
- **PS1 games**: POPStarter `.VCD` files in `mass0:/POPS/`, with `POPSTARTER.ELF` and `POPS_IOX.PAK` in the same
  folder. Only from a USB drive.
- **Apps**: `APPS/` on the device NULD starts from, as a loose `.elf` or a folder with `title.cfg` (`title=`,
  `boot=`). Apps from the home server's `APPS/` are downloaded to `nuld/red.elf` and run from there; only the ELF is
  downloaded, so an app that reads other files from its folder still has to be on the USB.

## Limits

- Up to 1024 entries.
- Neutrino takes about 255 bytes of arguments in total. A very long ISO path makes the launch fail with "ISO name too
  long for Neutrino: shorten it".
- An ISO with no `SYSTEM.CNF` serial and no OPL-style name prefix (`SLUS_209.46.Title.iso`) is skipped.
