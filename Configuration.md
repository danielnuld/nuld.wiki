# Configuration

**English** · [Español](Configuration-es) · [Português](Configuration-pt)

NULD's settings live in `nuld/config.ini` on the device NULD starts from (`mass0:/nuld/config.ini`, or the MMCE's
SD card). It is written on the first boot from a commented template in
[`src/config.c`](https://github.com/danielnuld/nuld/blob/master/src/config.c), and read at boot. The
[setup wizard](Installation#first-boot) (START) edits the main keys for you, and its PHONE tab lets a phone or PC
edit them all: see [Web config](Web-Config).

The keys are in Spanish in every language. The comments follow `[ui] idioma`: when you change the language, a file
NULD wrote is rewritten in the new language with every value kept. A file you wrote from scratch is left alone.
Lines starting with `;` are comments.

## Buttons

| Button | What it does |
|---|---|
| Left / right (up / down in grid and list) | Move through the library. In the list, left / right jump 8 rows |
| L1 / R1 | Filter: all, favourites, PS2, PS1, apps (filters with nothing in them are skipped) |
| Square | Change view: carousel, grid, list (remembered in `nuld/estado.ini`) |
| Triangle | Per-game options (PS2 games) |
| Circle | The game's achievements, when it has a set |
| X | Play |
| START | The setup wizard |
| SELECT | Status: each game source (games found, or why it failed), the network, frame times |
| L2 + R2 together | Switch the menu between 720p and 480i for a CRT TV. Works blind, and is saved |

## config.ini, section by section

Defaults are the values in the template.

### `[ui]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `idioma` | `es`, `en`, `pt` | `es` | Language of the interface, the in-game menu and the file's comments |
| `tema` | `torres`, `nuld`, `cristal`, `aurora`, `liquid`, `onda`, `orbit`, `techstep`, `wireframe`, `neuro`, `fosforo`, `papel`, or the name of a folder in `nuld/themes` | `torres` | The [theme](Themes). If the named theme is missing, NULD starts with Torres |

### `[juegos]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `origen` | comma-separated: `usb`, `hdd`, `mx4sio`, `ilink`, `mmce`, `udpbd`, `udpfs` | `usb` | Where to look for PS2 games (`DVD/` and `CD/` folders). `hdd` is the internal disk, exFAT or HD Loader. An unknown value falls back to `usb` with a notice. See [Game sources](Game-Sources) |
| `servidor` | an IP, or empty | empty | udpfs: the IP of a game server running `nuld_catalog.py`. Empty = any udpfs server on the network, using the fixed IP of `[red]`, without online covers or achievements |
| `logo` | `si`, `no` | `no` | `si` shows the PlayStation 2 logo before each game, as with a disc. A game from another region than the console may not start this way |

Settings, covers, Neutrino, POPS and APPS always stay on the device NULD starts from.

### `[memorycard]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `modo` | `juego`, `compartida`, `fisica` | `juego` | `juego` = a virtual card per game (`VMC/<serial>.bin` on the game's device, made on first play); `compartida` = one virtual card for all (`VMC/NULD.bin`); `fisica` = the card in slot 1. See [Memory cards](Memory-Cards) |

### `[video]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `modo` | `nativo`, `480p`, `1080i` | `480p` | Video mode of the games (forced through Neutrino's GS mode selector; `nativo` leaves the game's own) |
| `pantalla` | `720p`, `480i` | `720p` | The menu's own output. `480i` is for a CRT TV (576i on PAL consoles); with it, games default to native too. L2+R2 switches it and saves it here |

There is no 720p for games: the GS only scales lines by whole numbers, so a game's ~448 lines would come out squashed
or cropped; 1080i fills an HDTV best.

### `[sonido]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `volumen` | `0`-`100` | `100` | Volume of the menu sounds |

### `[red]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `ip` | `dhcp`, or a fixed IP | `dhcp` | The PS2's address. UDPBD and udpfs without a catalog need a fixed IP |
| `mascara` | netmask | `255.255.255.0` | With a fixed IP |
| `puerta` | gateway IP | empty | With a fixed IP |
| `dns` | DNS server IP | empty | Also works with DHCP (e.g. `1.1.1.1`). If the router gives none, NULD uses 1.1.1.1 |

### `[portadas]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `descargar` | `si`, `no` | `si` | Download missing covers at boot, with the network cable in. See [Covers and art](Covers-and-Art) |

### `[actualizaciones]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `buscar` | `si`, `no` | `si` | At boot, with the cable in, look for a newer NULD release (installed with START). See [Updates](Updates) |

### `[logros]`

| Key | Values | Default | What it does |
|---|---|---|---|
| `activos` | `si`, `no` | `si` | RetroAchievements through the xeRAbora client. `no` = no achievements at all |
| `servidor` | an IP, or empty | empty | The client's IP; empty = look for it on the network. See [Achievements](Achievements) |

### `[jellyfin]`

Read by the companion app [ORBIT Jellyfin](https://github.com/danielnuld/orbit-jellyfin) (installed as an app in
`APPS/`), not by NULD itself.

| Key | Default | What it does |
|---|---|---|
| `servidor` | empty | The home Jellyfin server (`http://IP:8096`); empty = no Jellyfin |
| `usuario`, `clave` | empty | User and password |
| `subtitulos` | `spa` (`por` in the Portuguese template) | Text subtitle languages in order of preference (`spa`, `eng`, `por`...), `no` = none. During the video, square changes the track |

### `[igr]`

From a game started through NULD's Neutrino. See [In-game menu](In-Game-Menu).

| Key | Default | What it does |
|---|---|---|
| `menu` | `L1+L2+R1+R2+START+SELECT` | Opens the in-game menu over the paused game |
| `reiniciar` | empty (off) | Restarts at once, without the menu |
| `apagar` | `L1+L2+R1+R2+L3+R3` | Powers the console off at once |

Buttons: `L1 L2 R1 R2 L3 R3 START SELECT ARRIBA ABAJO IZQUIERDA DERECHA TRIANGULO CIRCULO X CUADRADO` (English names
`UP DOWN LEFT RIGHT TRIANGLE CIRCLE CROSS SQUARE` work too), joined with `+`, any case. Empty = off. An unknown name
turns that combo off rather than guess.

## Per-game options (triangle)

Triangle on a PS2 game opens its options panel. Up / down pick a row, left / right (or X) change it, triangle or
circle close and save. The card at the top right shows the game's newest save and its 3D icon.

| Row | Values | Saved as |
|---|---|---|
| Video | Default, Native, 480p, 1080i | `video = nativo \| 480p \| 1080i` |
| Compatibility | No, 1, 2, 3 (added to the forced video mode, so it only applies with 480p or 1080i) | `compat = 1-3` |
| Memory card | Default, per-game virtual, shared virtual, physical (slot 1). HD Loader games: physical only | `mc = juego \| compartida \| fisica` |
| Fast reads (0), Synchronous reads (2), No syscall hooks (3), Emulate DVD-DL (5), Fix buffer overrun (7) | Yes / No each | `gc = ` the Neutrino `-gc` modes that are on, e.g. `gc = 23` |

The choices go to `nuld/juegos.ini`: one section per serial (dash form, e.g. `[SLUS-20946]`) with only the keys
that differ from the defaults. Example:

```ini
[SLUS-21376]
video = 1080i
gc = 2
mc = fisica
```

## Other files NULD writes

| File | What it is |
|---|---|
| `nuld/estado.ini` | The last view (`[ui] vista`) |
| `nuld/ra/<serial>.txt` | Cached RetroAchievements hash per game |
| `nuld/red.elf` | The last app downloaded from the home server |
| `launcher.txt` (drive root) | The log: sources, network, covers, launches, updates |
