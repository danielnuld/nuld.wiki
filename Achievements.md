# Achievements

**English** · [Español](Achievements-es) · [Português](Achievements-pt)

NULD brings [RetroAchievements](https://retroachievements.org/) to a real PS2 with the help of the
[xeRAbora](https://github.com/hacan359/xerabora) client, which runs on a PC or server on your home network and is
signed in to your RetroAchievements account.

## Setup

1. On a PC or server on the same network, run the xeRAbora client **v0.1.0-alpha.9** and sign in. That is the
   version NULD is tested with: xeRAbora is in active development and newer releases may change the protocol.
   Download: https://github.com/hacan359/xerabora/releases/tag/v0.1.0-alpha.9
2. On the PS2, keep `[logros] activos = si` (the default) and plug in the network cable.
3. Leave `[logros] servidor` empty to find the client on the network, or set its IP.

## How it works

- **Identify**: when you select a PS2 game, NULD computes its rcheevos-compatible hash (MD5 of the boot executable's
  name and bytes, as rcheevos' `rc_hash_ps2`) and caches it in `nuld/ra/<serial>.txt`. Games from the
  [home server](Home-Server) get the hash from the catalog.
- **Ask**: NULD asks the client (UDP 18194) whether the game has a set. Games with one show the achievements tag and
  how many achievements it has.
- **List**: circle opens the full list with points and your progress, read from the client's page (port 18280).
  Up / down move, left / right page, circle or triangle close.
- **Play**: press X any time; NULD does not wait for the answer. The launch screen says "With achievements", or "No
  achievements: no answer yet".
- **In the game**: the launcher hands Neutrino the game's watch list from the client, and NULD's Neutrino fork loads
  an agent, `raagent.irx`, on Neutrino's network stack. Each frame the game's watched memory is copied to the agent,
  which streams it to the client; the client unlocks the achievements on your profile.
- **Unlock notice**: when the client announces an unlock, the game pauses for about 2.5 seconds under a box with
  "ACHIEVEMENT UNLOCKED 5 PTS" (or the Spanish / Portuguese text) and the achievement's title. The titles come from
  the client's list at launch (the ones still to earn, up to 128 per game).

Notices on the home screen: "Achievements: no network" (no cable or no address), "Achievements: no server" (the client
did not answer: set its IP in `[logros] servidor`).

## What has no achievements

- HD Loader games and the disc in the drive (there is no ISO file to hash).
- PS1 games and apps.
- Games started with the official Neutrino build instead of NULD's fork (NULD checks `neutrino/neutrino.elf`).

## Code

- [`src/achievements.c`](https://github.com/danielnuld/nuld/blob/master/src/achievements.c),
  [`src/achievements_io.c`](https://github.com/danielnuld/nuld/blob/master/src/achievements_io.c): hash, client
  protocol, watch list.
- [`src/ra.c`](https://github.com/danielnuld/nuld/blob/master/src/ra.c): the launcher's glue (worker, cache, list).
- [`third_party/neutrino-igr/raagent`](https://github.com/danielnuld/nuld/tree/master/third_party/neutrino-igr/raagent):
  the IOP agent; [`third_party/neutrino-igr/ra.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/ra.c):
  the snapshot side inside the game.
