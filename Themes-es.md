# Temas

[English](Themes) · **Español** · [Português](Themes-pt)

Desde la v1.3 NULD tiene doce temas incluidos, y cualquier otro tema es una carpeta que pones en la unidad. Cada tema
tiene sus propios colores, fondo animado, pantalla de carga, pantalla de lanzamiento y forma de marcar el juego
seleccionado. La distribución es la misma en todos.

## Elegir un tema

Presiona START, ve a **Tema** y muévete con izquierda / derecha: cada tema se muestra al instante detrás del panel.
**Guardar** lo guarda como `[ui] tema` en `config.ini`. También puedes escribir la clave a mano.

| Tema | `tema =` | Notas |
|---|---|---|
| Torres | `torres` | El predeterminado: prismas de luz en una noche azul |
| NULD | `nuld` | Negro y verde ácido, el aspecto de la v1.2 |
| Cristal | `cristal` | |
| Aurora | `aurora` | |
| Liquid | `liquid` | Título cromado |
| Onda | `onda` | |
| Orbit | `orbit` | Título cromado |
| Techstep | `techstep` | |
| Wireframe | `wireframe` | Fantasma magenta en el título |
| Neuro | `neuro` | |
| Fósforo | `fosforo` | Líneas de barrido, portadas desenfocadas en un solo color |
| Papel | `papel` | |

Solo Torres y NULD se han medido en una consola (60 cuadros por segundo en una SCPH-75001); los otros diez corrieron
en la misma consola sin tirones visibles, pero no se midieron.

## Hacer un tema

La guía completa es [`docs/themes.md`](https://github.com/danielnuld/nuld/blob/master/docs/themes.es.md), con un
ejemplo que funciona en [`docs/themes/ocaso`](https://github.com/danielnuld/nuld/tree/master/docs/themes/ocaso). El
[creador de temas](https://danielnuld.github.io/nuld/themes.html) arma la carpeta en el navegador, con una vista
previa en vivo de la pantalla principal, y la descarga como zip.

```
nuld/themes/
└── ocaso/              el nombre de la carpeta es lo que guarda config.ini ([ui] tema = ocaso)
    ├── theme.ini       nombre, base y colores
    └── fondo.jpg       opcional: la imagen de fondo (o fondo.png)
```

- La carpeta va en `nuld/themes/` en el dispositivo desde el que arranca NULD (la USB, o la tarjeta del MMCE).
- Se leen hasta **8** carpetas. Una carpeta con el nombre de un tema incluido se omite. Nombres de carpeta: 31
  caracteres como máximo; letras y dígitos simples son lo más seguro.
- Tus temas aparecen después de los incluidos en el selector.

### theme.ini

```ini
nombre = Ocaso        ; el nombre que se muestra en el panel de configuración (el de la carpeta si falta)
base = nuld           ; el tema incluido del que parte este (nuld si falta)

[colores]             ; RRGGBB, sin "#". Cualquier color que omitas conserva el de la base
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

`base` le da a tu tema todo lo que no es un color: las pantallas de carga y de lanzamiento (y el sonido de carga), lo
que se dibuja alrededor de la portada seleccionada, el fondo animado (salvo que pongas una imagen) y cómo se dibuja
el título. Las luces propias de la base conservan sus colores, así que elige una base que combine con los tuyos.
`nuld` es la más neutra: sus esquinas siguen tu `acento`.

| Clave | Se usa para |
|---|---|
| `fondo` | el fondo donde no se dibuja nada más; lo que se ve si la imagen no se puede leer |
| `panel` | paneles: configuración, opciones, la ficha del juego, el panel detrás de la lista |
| `fila` | la fila seleccionada; el marco de las opciones desactivadas |
| `borde` | bordes de 1 px de paneles, portadas y etiquetas; líneas divisorias |
| `tenue` | lo desactivado: opciones sin marcar, trofeos no conseguidos |
| `texto` | títulos y texto principal |
| `texto2` | texto secundario |
| `etiqueta` | etiquetas pequeñas en la fuente monoespaciada (seriales, contadores, la línea de estado) |
| `acento` | la selección. `acento = portada` sigue el color de la portada seleccionada |
| `acero` | rellenos discretos: opciones activadas, la parte vacía de las barras |
| `inverso` | texto dibujado sobre un relleno de `acento` o `texto` |

### La imagen de fondo

- `fondo.jpg` o `fondo.png` (si están los dos, gana el JPG), **1280 x 720**, de menos de 4 MB. JPEG baseline o
  progresivo, RGB; la transparencia del PNG sale casi negra.
- La consola la convierte una vez a color de 15 bits con tramado (unos segundos de pantalla negra al arrancar). El
  grano de película se convierte en puntos: mantenla limpia.
- Reemplaza el fondo animado de la base. Mantenla tranquila donde va el texto: arriba a la izquierda, la mitad
  izquierda, la parte de abajo.
- Una imagen a pantalla completa le cuesta a la consola unos 3 ms por cuadro.

### Lo que un tema no puede cambiar

Posiciones y tamaños, fuentes, iconos, sonidos, animaciones nuevas, y los colores propios de las pantallas de carga y
de lanzamiento.

### Si no aparece

- La carpeta tiene que estar en `nuld/themes/<nombre>/theme.ini` en el mismo dispositivo que `nuld/config.ini`.
- Un color que no sea exactamente seis dígitos hexadecimales se ignora.
- Un color plano en lugar de tu imagen significa que no se pudo decodificar (JPEG CMYK, más de 4 MB) o que se acabó
  la memoria: guárdala de nuevo como un JPEG RGB normal, de 1280 x 720.
- Si el tema de `config.ini` ya no está, NULD arranca con Torres.

Para compartir un tema, comprime la carpeta en un zip; di en qué versión de NULD lo hiciste, e incluye solo arte que
tengas permiso para compartir.
