# Memory cards

**English** · [Español](Memory-Cards-es) · [Português](Memory-Cards-pt)

PS2 games started through Neutrino can save to a **virtual memory card** (an 8 MB card image file) or to the
**physical card** in slot 1. Pick the default in `[memorycard] modo`, in the setup wizard, or per game with triangle.

| Mode | `config.ini` value | Where saves go |
|---|---|---|
| Per-game virtual (default) | `juego` | `VMC/<serial>.bin` on the game's own device, e.g. `VMC/SLUS-21376.bin` |
| Shared virtual | `compartida` | `VMC/NULD.bin` on the game's device, one card for all games |
| Physical | `fisica` | the memory card in slot 1 |

- A virtual card is created the first time you play the game ("Creating virtual memory card (8 MB)", a few seconds).
- Neutrino serves it as the card in **slot 1**.
- The format is the one Neutrino's `mc_emu` serves (8 MB, no ECC); the code is
  [`src/vmc.c`](https://github.com/danielnuld/nuld/blob/master/src/vmc.c).
- Cards coming from ORBIT: where `VMC/ORBIT.bin` exists, it keeps being used as the shared card.

## Special cases

- **HD Loader games** can only use the physical card (HD Loader partitions are read-only).
- **Games on an MMCE** (SD2PSX, MemCard PRO 2) do not get a NULD virtual card: the MMCE switches to its own card
  for that game.
- **Any MMCE in the console** gets the game's ID at every launch, whatever the game's source, and switches to that
  game's card. If you want saves to go there rather than to the USB's virtual card, set the game's memory card to
  `fisica` (triangle), or `[memorycard] modo = fisica` for every game.
- **Games on the home server** keep their virtual cards on the server, in `<root>/VMC/`; the catalog creates them.
  See [Home server](Home-Server).

## Save icons

The detail card shows the game's newest save and its 3D icon, read from the card the game uses: the virtual card, or
the physical card in slot 1 when chosen. When you change a game's memory card with triangle, the icon is read again
from the new card.

## The boot stub: BOOT/NULD.ELF

NULD writes a small program, `BOOT/NULD.ELF`, to a memory card: one that already has a `BOOT/` folder (OSDMenu,
FreeMcBoot), else the first card found. A notice says when it was written. The setup wizard's **Boot stub on** row
picks the card (MC1 or MC2).

The stub is needed because after the in-game Restart only the ROM is left, so the way back has to start on a memory
card. It brings up the USB and runs `mass0:/launcher.elf`; with no USB, it asks for it and retries by itself. It can
also be FreeMcBoot's or OSDMenu's autoboot. Source: [`boot/boot.c`](https://github.com/danielnuld/nuld/blob/master/boot/boot.c).

- The launcher itself is only ever updated on the USB; the stub just starts it.
- `BOOT/ORBIT.ELF` (ORBIT's name until v1.1) is kept up to date where it exists, never created.
- The stub is installed when an in-game menu or restart combo is set (`[igr] menu` is on by default).
- With no memory card there is no way back from a game; the launcher still works.

See [Installation](Installation#freemcboot-autoboot-and-the-way-back-from-a-game) for setting FreeMcBoot to start it.
