# Testing

## Host selftests: `make test`

The pure modules carry their own tests behind `#ifdef SELFTEST` and are built for the host by `make test` (or
`./build.sh test`). No PS2 toolchain is needed; the host needs a C compiler, OpenSSL (`libcrypto`), libjpeg and
libpng. CI runs it on every push and pull request
([`.github/workflows/build.yml`](https://github.com/danielnuld/nuld/blob/master/.github/workflows/build.yml)).

| Test | What it checks |
|---|---|
| `tools/lang_check.py` | Every English text has its Portuguese one in `lang_pt.c` |
| `gfx.c` | Render engine helpers, with the font data |
| `iso.c` | ISO9660 reading, serials and titles |
| `ini.c` | INI parsing and the template rewrite that keeps values across languages |
| `net.c` | Network helpers |
| `achievements.c` + `achievements_io.c` | Hash, watch list and client answers |
| `vmc.c` | Virtual memory card creation and reading |
| `update.c` | Update manifest parsing and version compare |
| `fmcb.c` | FreeMcBoot config edits |
| `combo.c` | Button combo parsing |
| `icon.c` | Save icon parsing |
| `cover.c` + `cover_img.c` | On-console cover decoding, resize and dither |

Some tests take real data through variables, e.g. `make test COVER_CHECK=...`, `VMC_CHECK`, `ICON_CHECK`, and
`RA_WL` / `RA_GAME` / `RA_CHECK` for a real watch list or client answer. The Python tools have their own:
`python3 tools/covers.py --selftest`, `python3 tools/fetch_covers.py --selftest`, `tools/font.py --selftest`.

CI also builds `launcher.elf` in the `ps2dev/ps2dev:v2.0.0` container on every push and PR, and a PR that touches the
release path (`release.yml`, `tools/`, `third_party/`) runs the release packaging unsigned as a dry run.

## PCSX2 is not the reference

[`tools/pcsx2/`](https://github.com/danielnuld/nuld/tree/master/tools/pcsx2) runs the launcher in PCSX2 on a headless
Linux box and drives the pad, for demos and quick checks. It is useful, but **the console decides**: timing is not
cycle-accurate and the GS behaves differently. [`docs/image-quality.md`](https://github.com/danielnuld/nuld/blob/master/docs/image-quality.md)
collects what was seen on a real console and not in PCSX2. Some lessons:

- **Texel sampling**: with point sampling, the console's GS samples textured quads half a texel above PCSX2, which
  drew a thin line above every glyph on the TV only. Fix: +1/2 texel on every point-sampled quad.
- **Leftover GS state**: the console keeps GS registers from the previous program; PCSX2 starts at zero. Write every
  register you depend on at init.
- **The TV needs time**: after a video mode change the HDMI adapter and TV take seconds to show a picture, so the
  loading screen holds 150 black frames first.
- **`clock()` lies**: it runs about 4x short on the PS2. Time with COP0.Count (294.912 MHz), summed per frame.
- **16-bit framebuffer**: smooth gradients band. Pre-dither static images offline straight to the RGB555 levels;
  dither big backgrounds on the EE at boot; use the GS dither only on small live gradients, and never on
  pre-dithered content.
- **Scaling softens**: bake every size shown at rest (covers in two sizes, rounded-corner discs per diameter).

How to debug an image problem on the console (from the same document):

1. Reproduce in PCSX2 first. If PCSX2 is clean, suspect a hardware difference or the video chain.
2. Rule out the video chain with solid untextured bars next to the suspect content.
3. Bisect on the console with one screen showing labelled variants, each changing one hypothesis.
4. Log numbers to `mass0:/*.txt` with COP0 timing.

## Always confirm on a real console

A change is done when it works on a PS2. Release notes say so when something was not tested on a console yet. Useful
on the console:

- `launcher.txt` logs the frame timing of the first windows (median, max, missed vsyncs), the sources, the network,
  covers, achievements, update checks and every launch's arguments.
- SELECT shows the status overlay with live frame times; left alone for 5 seconds it moves the selection by itself.
- [`docs/sources.md`](https://github.com/danielnuld/nuld/blob/master/docs/sources.md) is the sources ledger: each
  hardware, SDK and protocol claim the code relies on, with its source and whether it was verified, estimated or
  retracted.
