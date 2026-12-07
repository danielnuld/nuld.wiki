# Portadas y arte

[English](Covers-and-Art) · **Español** · [Português](Covers-and-Art-pt)

Las portadas viven en `covers/` en el dispositivo desde el que arranca NULD, en el formato `.c16` propio de NULD
(RGB555, con tramado previo):

| Archivo | Tamaño | Se usa para |
|---|---|---|
| `covers/<serial>.c16` | 256 x 368 | la portada seleccionada |
| `covers/<serial>_s.c16` | 184 x 264 | el carrusel y la lista |
| `covers/<serial>_h.c16` | la mitad | la cuadrícula; NULD la genera a partir de la grande la primera vez |

`<serial>` va con guion, p. ej. `SLUS-21376`. Los juegos de PS1 y las aplicaciones tienen portadas **cuadradas**
(256 x 256 y 184 x 184), como una caja de CD. Una aplicación no tiene serial, así que sus portadas llevan el título que
muestra NULD: `covers/<título>.c16` y `covers/<título>_s.c16`.

Un juego sin portada recibe una tarjeta dibujada.

## De dónde salen las portadas

Al arrancar, para cada entrada que aún no tiene portada, NULD prueba en este orden:

1. **La carpeta `ART/` de OPL**, en el dispositivo desde el que arranca NULD y en el dispositivo del propio juego:
   `ART/SLUS_209.46_COV.png` o `.jpg` para juegos, `ART/<archivo ELF>_COV.png` o `.jpg` para aplicaciones (por
   ejemplo `ART/OPNPS2LD.ELF_COV.png`). Los PNG transparentes se dibujan sobre el fondo de NULD.
2. **La carpeta `ART/` del servidor de casa**, para los juegos y aplicaciones listados desde el
   [catálogo](Home-Server-es).
3. **Internet**, con `[portadas] descargar = si` (el valor predeterminado) y el cable de red conectado: las portadas
   de PS2 desde [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers), las de PS1 desde xlenore/psx-covers, por
   HTTPS.

Cada imagen se decodifica, se redimensiona y se trama en la consola, y luego se guarda como el par `.c16`, así que los
arranques siguientes funcionan sin conexión. Un juego que obtuvo su portada de `ART/` no se descarga de internet. Las
portadas van apareciendo en la pantalla principal a medida que llegan.

La descarga de portadas necesita la red del launcher: no está disponible mientras UDPBD ocupa el adaptador. Si ves
"SIN DNS", pon `[red] dns = 1.1.1.1`.

## Hacer portadas en una PC

[`tools/covers.py`](https://github.com/danielnuld/nuld/blob/master/tools/covers.py) (en el zip de la versión como
`tools/covers.py`) convierte archivos PNG o JPG en el par `.c16`. Necesita Python 3, numpy y Pillow.

```sh
python3 covers.py IN_DIR OUT_DIR              # SLUS-21376.png -> SLUS-21376.c16 + SLUS-21376_s.c16
python3 covers.py IN_DIR OUT_DIR --square     # juegos de PS1 y aplicaciones
python3 covers.py IN_DIR OUT_DIR --no-dither  # redondeo simple en lugar de Floyd-Steinberg
```

Nombra los archivos de entrada por serial (`SLUS-21376.png`) para los juegos, o con el título que muestra NULD para
las aplicaciones. Copia el resultado a `covers/` en la USB. Las portadas de aplicaciones hechas con `covers.py` antes
de la v1.2.13 hay que hacerlas de nuevo con `--square`.

El redimensionado es Lanczos en luz lineal, seguido de difusión de error Floyd-Steinberg a los 32 niveles por canal del
framebuffer de 16 bits de la PS2. Consulta [Testing](Testing) para saber por qué.

[`tools/fetch_covers.py`](https://github.com/danielnuld/nuld/blob/master/tools/fetch_covers.py) hace la descarga en
una PC: lee el serial de cada ISO de una USB, descarga su portada de xlenore/ps2-covers y escribe el par en
`<usb>/covers/`. Las portadas que ya existen se conservan, salvo con `--force`.

```sh
python3 tools/fetch_covers.py USB_ROOT [--force]
```

## Iconos de partidas

No son portadas, pero se muestran en la ficha del juego: el icono 3D de la partida más reciente de cada juego, leído
de su memory card virtual (o de la física cuando el juego la usa). Para los juegos del servidor de casa, el catálogo
entrega el icono. Consulta [Memory cards](Memory-Cards-es).
