# Covers and art

**English** · [Español](Covers-and-Art-es) · [Português](Covers-and-Art-pt)

Covers live in `covers/` on the device NULD starts from, in NULD's own `.c16` format (RGB555, pre-dithered):

| File | Size | Used for |
|---|---|---|
| `covers/<serial>.c16` | 256 x 368 | the selected cover |
| `covers/<serial>_s.c16` | 184 x 264 | the carousel and list |
| `covers/<serial>_h.c16` | half size | the grid; made by NULD from the big one the first time |

`<serial>` is the dash form, e.g. `SLUS-21376`. PS1 games and apps have **square** covers (256 x 256 and
184 x 184), like a CD case. An app has no serial, so its covers are named after the title NULD shows:
`covers/<title>.c16` and `covers/<title>_s.c16`.

A game without a cover gets a drawn card.

## Where covers come from

At boot, for every entry with no cover yet, NULD tries in this order:

1. **OPL's `ART/` folder**, on the device NULD starts from and on the game's own device:
   `ART/SLUS_209.46_COV.png` or `.jpg` for games, `ART/<ELF file>_COV.png` or `.jpg` for apps (for example
   `ART/OPNPS2LD.ELF_COV.png`). Transparent PNGs are drawn over NULD's background.
2. **The home server's `ART/` folder**, for games and apps listed from the [catalog](Home-Server).
3. **The internet**, with `[portadas] descargar = si` (the default) and the network cable in: PS2 covers from
   [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers), PS1 covers from xlenore/psx-covers, over HTTPS.

Each image is decoded, resized and dithered on the console, then saved as the `.c16` pair, so later boots work
offline. A game that got its cover from `ART/` is not downloaded from the internet. Covers pop in on the home screen
as they arrive.

The cover download needs the launcher's network: it is not available while UDPBD holds the adapter. If you see "No
DNS", set `[red] dns = 1.1.1.1`.

## Making covers on a PC

[`tools/covers.py`](https://github.com/danielnuld/nuld/blob/master/tools/covers.py) (in the release zip as
`tools/covers.py`) turns PNG or JPG files into the `.c16` pair. It needs Python 3, numpy and Pillow.

```sh
python3 covers.py IN_DIR OUT_DIR              # SLUS-21376.png -> SLUS-21376.c16 + SLUS-21376_s.c16
python3 covers.py IN_DIR OUT_DIR --square     # PS1 games and apps
python3 covers.py IN_DIR OUT_DIR --no-dither  # plain rounding instead of Floyd-Steinberg
```

Name the input files by serial (`SLUS-21376.png`) for games, or by the title NULD shows for apps. Copy the results to
`covers/` on the USB. App covers made with `covers.py` before v1.2.13 have to be made again with `--square`.

The resize is Lanczos in linear light, then Floyd-Steinberg error diffusion to the 32 levels per channel of the
PS2's 16-bit framebuffer. See [Testing](Testing) for why.

[`tools/fetch_covers.py`](https://github.com/danielnuld/nuld/blob/master/tools/fetch_covers.py) does the download on
a PC instead: it reads each ISO's serial on a USB drive, downloads its cover from xlenore/ps2-covers and writes the
pair to `<usb>/covers/`. Existing covers are kept unless `--force`.

```sh
python3 tools/fetch_covers.py USB_ROOT [--force]
```

## Save icons

Not covers, but shown on the detail card: the 3D icon of each game's newest save, read from its virtual card (or the
physical card when the game uses it). For games on the home server, the catalog hands the icon over. See
[Memory cards](Memory-Cards).
