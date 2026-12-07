# Troubleshooting

**English** · [Español](Troubleshooting-es) · [Português](Troubleshooting-pt)

First stops:

- **SELECT** on the home screen shows each game source (games found, or why it failed) and the network.
- **`launcher.txt`** in the root of the drive NULD starts from logs each boot: the sources, the network, covers,
  achievements, the update check, and the exact arguments of each launch.

## Screen

**Black screen on a CRT TV.** The menu is 720p, which a CRT shows as black. Press **L2+R2** together (it works
blind) to switch the menu to 480i (576i on PAL consoles); it is saved as `[video] pantalla`. In 480i the games
default to their native video mode too.

**Black screen with a game.** Try 480p instead of native with triangle, or a compatibility mode. "Native" video mode
can give a black screen on some HDTV setups: there, keep the default 480p.

**Black screen after the loading screen, every boot (v1.2.8).** Set `[actualizaciones] buscar = no` in
`nuld/config.ini`, boot, update by hand, then set it back. Fixed in v1.2.11.

**A game does not start with the PlayStation 2 logo on.** A game from another region than the console (PAL on NTSC
or the reverse) may not start with `[juegos] logo = si`: set it back to `no`.

## Games

**A source shows no games.** SELECT lists every source and why it failed. Common reasons:

- The ISOs are not in `DVD/` or `CD/` at the root of the device.
- An ISO with no `SYSTEM.CNF` serial and no OPL-style name (`SLUS_209.46.Title.iso`) is skipped.
- A file over 4 GB on FAT32: format the drive as exFAT.
- `mx4sio` and `mmce` together: only MX4SIO is used. MX4SIO does not work with NULD running from an MMCE.
- UDPBD, or udpfs without a catalog: they need a fixed IP in `[red] ip` ("UDPBD / UDPFS without a catalog need a
  fixed IP"). "The UDPFS server did not answer (the PS2 is <ip>, same network?)" means the server was not found.
- An unknown word in `[juegos] origen`: NULD falls back to the USB and says so.

**"Neutrino missing: copy it to the neutrino/ folder".** `neutrino/neutrino.elf` is not on the drive NULD starts
from. Copy the zip's `neutrino/` folder.

**"ISO name too long for Neutrino: shorten it".** Neutrino takes about 255 bytes of arguments in total; rename the
ISO.

**"POPSTARTER.ELF and POPS_IOX.PAK missing in mass0:/POPS/".** PS1 games need both files in `POPS/` on the USB.

**"Could not create the virtual memory card".** The game's device has no room for an 8 MB card or cannot be written.

**Games from the home server freeze or fail.** Use a cable on both ends; udpfs does not survive WiFi packet loss.
Check `curl http://<server>:18290/catalog` and the firewall (UDP 62966, TCP 18290). See [Home server](Home-Server).

## Covers

**No covers.** Check the cable and `[portadas] descargar = si`. The line after the loading screen and `launcher.txt`
say which step failed.

- **"No DNS"**: set `[red] dns = 1.1.1.1`.
- With UDPBD in use, the launcher's network is not available ("the adapter belongs to UDPBD"), so nothing downloads.
- A game whose cover is not in xlenore's collection keeps the drawn card; make one with `covers.py`
  ([Covers and art](Covers-and-Art)).

## Achievements

- **"Achievements: no server"**: the xeRAbora client did not answer. Make sure it runs on the same network and set
  its IP in `[logros] servidor`.
- **"Achievements: no network"**: no cable, or no address.
- Use xeRAbora **v0.1.0-alpha.9**, the version NULD is tested with.
- HD Loader games, discs, PS1 games and apps have no achievements.

See [Achievements](Achievements).

## In-game menu

- The menu and combos need NULD's `neutrino/` (update it together with `launcher.elf`).
- **Restart does not come back to NULD**: FreeMcBoot must autoboot `mc?:/BOOT/NULD.ELF`; set it in the setup
  wizard's FreeMcBoot row. NULD running from an MMCE: point FMCB's autoboot at `mmce0:/launcher.elf`.
- An 8BitDo adapter with a DualSense could not pick an option in the menu (v1.2.4 notes); the menu closes by itself
  after 10 seconds without input. A wired controller works.

## Settings

**A setting has no effect.** Some are read only at boot: game sources and the network. The setup wizard restarts
NULD when you change those. Edits made by hand to `config.ini` apply at the next boot.

**Reporting a problem.** Open an [issue](https://github.com/danielnuld/nuld/issues) with your NULD version, console
model, the source of the game and the relevant lines of `launcher.txt`.
