# NULD

**English** · [Español](Home-es) · [Português](Home-pt)

NULD is a game launcher that runs on a real PlayStation 2. It lists your games with their covers, starts them
through [Neutrino](https://github.com/rickgaiser/neutrino), and adds what a modern console menu has: covers
downloaded by the console itself, 3D save icons, virtual memory cards per game, an in-game menu, games served from a
home server, and RetroAchievements on real hardware. Its interface is in Spanish, English or Portuguese.

It was called ORBIT until v1.1. Upgrading keeps everything (see [Installation](Installation#coming-from-orbit)).

- **Website, screenshots and videos:** https://danielnuld.github.io/nuld/
- **User manual:** https://danielnuld.github.io/nuld/manual.html
- **Download:** [latest release](https://github.com/danielnuld/nuld/releases/latest)
- **Source:** https://github.com/danielnuld/nuld (GPL-3.0; the Neutrino fork is AFL-3.0)

## Features

- **Three views** of your library (carousel, grid, list) at 60 frames per second, with filters (All, PS2, PS1, Apps)
  and an animated loading screen.
- **Covers downloaded by the PS2** over HTTPS from [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers)
  (PS1 covers from xlenore/psx-covers), decoded and dithered on the console and saved to the USB. Covers from OPL's
  `ART/` folder are read too.
- **3D save icons**: the newest save of each game, read from the memory card (or its virtual card), spinning on the
  detail card.
- **Every source Neutrino knows**: USB, internal HDD (exFAT or HD Loader), MX4SIO, iLink, MMCE, UDPBD, and a
  **home game server** (udpfs + NULD's catalog service) whose games list instantly and keep covers, achievements
  and save icons.
- **Virtual memory cards**, one per game (or one shared), created on first play, on the game's own device.
- **Per-game options** (triangle): video mode (native, 480p or 1080i), compatibility modes, memory card.
- **CRT TVs**: L2+R2 switches the menu between 720p and 480i (576i on PAL consoles), even blind.
- **In-game menu**: hold L1+L2+R1+R2+START+SELECT in a game to pause it and restart or power off; plus direct
  restart and power-off combos (In Game Reset).
- **RetroAchievements on the console** through the [xeRAbora](https://github.com/hacan359/xerabora) client on your
  home network, with an unlock notice inside the game.
- **Discs, PS1 and apps**: boots the disc in the drive, PS1 games through POPStarter, and homebrew from `APPS/`.
- **Setup wizard** on the first boot (START reopens it), including installing NULD's boot stub on a memory card and
  setting FreeMcBoot 1.966 to start it.
- **Self-update**: with the network cable in, NULD finds a newer signed release and installs it with START.
- **Twelve themes**, plus themes anybody can make from a folder with a `theme.ini` and a picture.

## User guide

- [Installation](Installation): the USB drive, first boot, FreeMcBoot autoboot, coming from ORBIT
- [Configuration](Configuration): every key of `config.ini`, the per-game options, the buttons
- [Game sources](Game-Sources): USB, HDD, HD Loader, MMCE, MX4SIO, iLink, UDPBD, udpfs, discs, PS1, apps
- [Home server](Home-Server): udpfs + `nuld_catalog.py` on Linux
- [Covers and art](Covers-and-Art): downloads, `covers.py`, OPL's `ART/` folder
- [Memory cards](Memory-Cards): per-game, shared and physical cards; the boot stub
- [Achievements](Achievements): RetroAchievements with the xeRAbora client
- [Themes](Themes): the built-in themes and making your own
- [In-game menu](In-Game-Menu): combos, restart and power off
- [Updates](Updates): how self-update works
- [Troubleshooting](Troubleshooting): common problems and the log

## Developers

- [Building](Building)
- [Architecture](Architecture)
- [Testing](Testing)
- [Release process](Release-Process)
- [Contributing](Contributing)

## Requirements

- A PS2 that can run homebrew (FreeMcBoot or similar). Tested on a slim SCPH-75001.
- A USB drive (FAT32; exFAT for ISOs over 4 GB), or an MMCE (SD2PSX, MemCard PRO 2) instead.
- Network (optional): built-in Ethernet on slim models, the network adapter on fat ones. Wired.
