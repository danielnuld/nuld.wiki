# In-game menu and IGR

**English** · [Español](In-Game-Menu-es) · [Português](In-Game-Menu-pt)

NULD ships a fork of Neutrino (`third_party/neutrino-igr`, AFL-3.0) that adds an in-game menu and In Game Reset
(IGR) to the games it starts. The IGR technique is ported from Open PS2 Loader.

## The combos

Set in `config.ini` `[igr]` (see [Configuration](Configuration#igr)):

| Key | Default | What it does |
|---|---|---|
| `menu` | `L1+L2+R1+R2+START+SELECT` | Pauses the game and opens the menu |
| `reiniciar` | empty (off) | Restarts the console at once |
| `apagar` | `L1+L2+R1+R2+L3+R3` | Powers the console off at once |

Hold all the buttons of a combo together.

## The menu

The menu draws a box over the paused game with three items: **Restart**, **Power off**, **Cancel** (in the language
of `[ui] idioma`).

- Up / down move; X picks; circle or START cancel. The cursor starts on Cancel.
- With no new press for 10 seconds the menu closes by itself and the game goes on (a controller whose input is not
  read can no longer leave a game frozen).
- The menu waits for a moment when the game is not drawing (up to 2 seconds) before it shows.

## Restart: back to NULD

Restart reboots the console as when powered on. To land back in NULD, FreeMcBoot must autoboot `mc?:/BOOT/NULD.ELF`,
the [boot stub](Memory-Cards#the-boot-stub-bootnuldelf) NULD installs. The setup wizard sets that up
([Installation](Installation#freemcboot-autoboot-and-the-way-back-from-a-game)).

## Requirements and limits

- The menu and the combos only work in games started from NULD through its own `neutrino/neutrino.elf`. NULD checks
  that file at boot; with the official Neutrino build, games start without them.
- Update `neutrino/` together with `launcher.elf` (the menu lives in `neutrino/modules/ee_core.elf`).
- The release notes report that an 8BitDo adapter with a DualSense could still not pick an option in the menu
  (v1.2.4); a wired controller works.

## In the source

| File | What it is |
|---|---|
| [`third_party/neutrino-igr/igr.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/igr.c) | The pad hook and the combos, ported from OPL's `padhook.c` |
| [`third_party/neutrino-igr/menu.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/menu.c) | The menu and the achievement unlock notice |
| [`third_party/neutrino-igr/patch_neutrino.py`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/patch_neutrino.py) | Edits applied to a Neutrino checkout |
| [`tools/build_neutrino.sh`](https://github.com/danielnuld/nuld/blob/master/tools/build_neutrino.sh) | Builds the fork (see [Building](Building)) |

The fork adds these options to `neutrino.elf`, passed by the launcher: `-igr=<mask>` (restart combo),
`-igrmenu=<mask>`, `-igroff=<mask>`, `-igrexit=rom0:OSDSYS` (what Restart runs), `-igrlang=en|pt`, and `-cfg=ra`
with the achievements watch list.
