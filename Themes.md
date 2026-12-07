# Themes

**English** · [Español](Themes-es) · [Português](Themes-pt)

Since v1.3 NULD has twelve built-in themes, and any other theme is a folder you drop on the drive. Each theme has its
own colours, animated background, loading screen, launch screen and way of marking the selected game. The layout is
the same in all of them.

## Picking a theme

Press START, go to **Theme** and move left / right: each theme is shown at once behind the panel. **Save** keeps it as
`[ui] tema` in `config.ini`. You can also write the key by hand.

| Theme | `tema =` | Notes |
|---|---|---|
| Torres | `torres` | The default: prisms of light in a blue night |
| NULD | `nuld` | Black and acid green, the v1.2 look |
| Cristal | `cristal` | |
| Aurora | `aurora` | |
| Liquid | `liquid` | Chrome title |
| Onda | `onda` | |
| Orbit | `orbit` | Chrome title |
| Techstep | `techstep` | |
| Wireframe | `wireframe` | Magenta ghost on the title |
| Neuro | `neuro` | |
| Fósforo | `fosforo` | Scanlines, covers out of focus in one colour |
| Papel | `papel` | |

Only Torres and NULD have been timed on a console (60 frames per second on a SCPH-75001); the other ten ran on the
same console without visible stutter but were not timed.

## Making a theme

The full guide is [`docs/themes.md`](https://github.com/danielnuld/nuld/blob/master/docs/themes.md), with a working
example in [`docs/themes/ocaso`](https://github.com/danielnuld/nuld/tree/master/docs/themes/ocaso). The
[theme maker](https://danielnuld.github.io/nuld/themes.html) builds the folder in the browser, with a live preview of
the home screen, and downloads it as a zip.

```
nuld/themes/
└── ocaso/              the folder's name is what config.ini stores ([ui] tema = ocaso)
    ├── theme.ini       name, base and colours
    └── fondo.jpg       optional: the background picture (or fondo.png)
```

- The folder goes in `nuld/themes/` on the device NULD starts from (the USB, or the MMCE card).
- Up to **8** folders are read. A folder named like a built-in theme is skipped. Folder names: 31 characters at
  most; plain letters and digits are the safe choice.
- Your themes come after the built-in ones in the selector.

### theme.ini

```ini
nombre = Ocaso        ; the name shown in the setup panel (the folder's name if missing)
base = nuld           ; the built-in theme this one starts from (nuld if missing)

[colores]             ; RRGGBB, no "#". Any colour you leave out keeps the base's
fondo = 0E0714
panel = 1A0F22
fila = 3A2140
borde = 6A4A66
tenue = 5A4458
texto = FFF4E8
texto2 = E8D2C4
etiqueta = C9A9A0
acento = FF8A3C
acero = 2A1830
inverso = 0E0714
```

`base` gives your theme everything that is not a colour: the loading and launch screens (and the loading sound),
what is drawn round the selected cover, the animated background (unless you give a picture), and how the title is
drawn. The base's own lights keep their colours, so pick a base that goes with yours. `nuld` is the most neutral: its
corners follow your `acento`.

| Key | Used for |
|---|---|
| `fondo` | the ground where nothing else is drawn; what shows if the picture cannot be read |
| `panel` | panels: setup, options, the detail card, the pane behind the list |
| `fila` | the selected row; the frame of the options that are off |
| `borde` | 1-px edges of panels, covers and chips; rules |
| `tenue` | what is off: unchecked options, trophies not earned |
| `texto` | titles and main text |
| `texto2` | secondary text |
| `etiqueta` | small labels in the mono font (serials, counters, the status line) |
| `acento` | the selection. `acento = portada` follows the colour of the selected cover |
| `acero` | quiet fills: options that are on, the empty part of bars |
| `inverso` | text drawn on an `acento` or `texto` fill |

### The background picture

- `fondo.jpg` or `fondo.png` (the JPG wins if both are there), **1280 x 720**, under 4 MB. JPEG baseline or
  progressive, RGB; PNG transparency comes out near black.
- The console converts it once to 15-bit colour with dithering (a few seconds of black at start-up). Film grain turns
  into dots: keep it clean.
- It replaces the base's animated background. Keep it calm where the text goes: top left, the left half, the bottom.
- A full-screen picture costs the console about 3 ms per frame.

### What a theme cannot change

Positions and sizes, fonts, icons, sounds, new animations, and the loading and launch screens' own colours.

### If it does not show up

- The folder must be at `nuld/themes/<name>/theme.ini` on the same device as `nuld/config.ini`.
- A colour that is not exactly six hex digits is ignored.
- A flat colour instead of your picture means it could not be decoded (CMYK JPEG, over 4 MB) or memory ran out: save
  it again as a plain RGB JPEG, 1280 x 720.
- If the theme in `config.ini` is gone, NULD starts with Torres.

To share a theme, zip the folder; say which NULD version you made it on, and only include artwork you may share.
