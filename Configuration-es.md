# Configuración

[English](Configuration) · **Español** · [Português](Configuration-pt)

La configuración de NULD vive en `nuld/config.ini` en el dispositivo desde el que arranca NULD
(`mass0:/nuld/config.ini`, o la SD del MMCE). Se escribe en el primer arranque a partir de una plantilla comentada en
[`src/config.c`](https://github.com/danielnuld/nuld/blob/master/src/config.c), y se lee al arrancar. El
[asistente de configuración](Installation-es#primer-arranque) (START) edita las claves principales por ti, y su pestaña MÓVIL deja que un móvil o PC
las edite todas: consulta [Configuración web](Web-Config-es).

Las claves están en español en todos los idiomas. Los comentarios siguen a `[ui] idioma`: cuando cambias el idioma,
un archivo que escribió NULD se reescribe en el idioma nuevo conservando todos los valores. Un archivo que escribiste
tú desde cero no se toca. Las líneas que empiezan con `;` son comentarios.

## Botones

| Botón | Qué hace |
|---|---|
| Izquierda / derecha (arriba / abajo en cuadrícula y lista) | Moverse por la biblioteca. En la lista, izquierda / derecha saltan 8 filas |
| L1 / R1 | Filtro: todo, favoritos, PS2, PS1, apps (los filtros vacíos se saltan) |
| Cuadrado | Cambiar de vista: carrusel, cuadrícula, lista (se recuerda en `nuld/estado.ini`) |
| Triángulo | Opciones del juego (juegos de PS2) |
| Círculo | Los logros del juego, cuando tiene un set |
| X | Jugar |
| START | El asistente de configuración |
| SELECT | Estado: cada origen de juegos (juegos encontrados, o por qué falló), la red, los tiempos de cuadro |
| L2 + R2 a la vez | Cambiar el menú entre 720p y 480i para un televisor CRT. Funciona sin ver la pantalla, y se guarda |

## config.ini, sección por sección

Los valores predeterminados son los de la plantilla.

### `[ui]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `idioma` | `es`, `en`, `pt` | `es` | Idioma de la interfaz, del menú dentro del juego y de los comentarios del archivo |
| `tema` | `torres`, `nuld`, `cristal`, `aurora`, `liquid`, `onda`, `orbit`, `techstep`, `wireframe`, `neuro`, `fosforo`, `papel`, o el nombre de una carpeta de `nuld/themes` | `torres` | El [tema](Themes-es). Si el tema indicado no está, NULD arranca con Torres |

### `[juegos]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `origen` | separados por comas: `usb`, `hdd`, `mx4sio`, `ilink`, `mmce`, `udpbd`, `udpfs` | `usb` | Dónde buscar juegos de PS2 (carpetas `DVD/` y `CD/`). `hdd` es el disco interno, exFAT o HD Loader. Un valor desconocido vuelve a `usb` con un aviso. Consulta [Orígenes de juegos](Game-Sources-es) |
| `servidor` | una IP, o vacío | vacío | udpfs: la IP de un servidor de juegos con `nuld_catalog.py`. Vacío = cualquier servidor udpfs de la red, con la IP fija de `[red]`, sin portadas ni logros por red |
| `logo` | `si`, `no` | `no` | `si` muestra el logo de PlayStation 2 antes de cada juego, como con un disco. Un juego de otra región que la consola puede no arrancar así |

La configuración, las portadas, Neutrino, POPS y APPS siempre quedan en el dispositivo desde el que arranca NULD.

### `[memorycard]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `modo` | `juego`, `compartida`, `fisica` | `juego` | `juego` = una memory card virtual por juego (`VMC/<serial>.bin` en el dispositivo del juego, se crea al jugar); `compartida` = una virtual para todos (`VMC/NULD.bin`); `fisica` = la de la ranura 1. Consulta [Memory cards](Memory-Cards-es) |

### `[video]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `modo` | `nativo`, `480p`, `1080i` | `480p` | Modo de video de los juegos (forzado con el selector de modo GS de Neutrino; `nativo` deja el del propio juego) |
| `pantalla` | `720p`, `480i` | `720p` | La salida del propio menú. `480i` es para un televisor CRT (576i en consolas PAL); con ese valor, los juegos también van en nativo por defecto. L2+R2 la cambia y la guarda aquí |

No hay 720p para los juegos: el GS solo escala líneas por números enteros, así que las ~448 líneas de un juego
saldrían aplastadas o recortadas; 1080i es lo que mejor llena un televisor HD.

### `[sonido]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `volumen` | `0`-`100` | `100` | Volumen de los sonidos del menú |

### `[red]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `ip` | `dhcp`, o una IP fija | `dhcp` | La dirección de la PS2. UDPBD y udpfs sin catálogo necesitan una IP fija |
| `mascara` | máscara de red | `255.255.255.0` | Con una IP fija |
| `puerta` | IP de la puerta de enlace | vacío | Con una IP fija |
| `dns` | IP del servidor DNS | vacío | También funciona con DHCP (p. ej. `1.1.1.1`). Si el router no da ninguno, NULD usa 1.1.1.1 |

### `[portadas]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `descargar` | `si`, `no` | `si` | Descargar las portadas que falten al arrancar, con el cable de red conectado. Consulta [Portadas y arte](Covers-and-Art-es) |

### `[actualizaciones]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `buscar` | `si`, `no` | `si` | Al arrancar, con el cable conectado, buscar una versión más nueva de NULD (se instala con START). Consulta [Actualizaciones](Updates-es) |

### `[logros]`

| Clave | Valores | Predeterminado | Qué hace |
|---|---|---|---|
| `activos` | `si`, `no` | `si` | RetroAchievements a través del cliente xeRAbora. `no` = nada de logros |
| `servidor` | una IP, o vacío | vacío | La IP del cliente; vacío = buscarlo en la red. Consulta [Logros](Achievements-es) |

### `[jellyfin]`

Lo lee la aplicación complementaria [ORBIT Jellyfin](https://github.com/danielnuld/orbit-jellyfin) (instalada como
aplicación en `APPS/`), no NULD.

| Clave | Predeterminado | Qué hace |
|---|---|---|
| `servidor` | vacío | El servidor Jellyfin de casa (`http://IP:8096`); vacío = sin Jellyfin |
| `usuario`, `clave` | vacío | Usuario y contraseña |
| `subtitulos` | `spa` (`por` en la plantilla en portugués) | Idiomas de subtítulos de texto en orden de preferencia (`spa`, `eng`, `por`...), `no` = ninguno. Durante el video, cuadrado cambia de pista |

### `[igr]`

Desde un juego iniciado con el Neutrino de NULD. Consulta [Menú dentro del juego](In-Game-Menu-es).

| Clave | Predeterminado | Qué hace |
|---|---|---|
| `menu` | `L1+L2+R1+R2+START+SELECT` | Abre el menú sobre el juego en pausa |
| `reiniciar` | vacío (desactivado) | Reinicia al instante, sin el menú |
| `apagar` | `L1+L2+R1+R2+L3+R3` | Apaga la consola al instante |

Botones: `L1 L2 R1 R2 L3 R3 START SELECT ARRIBA ABAJO IZQUIERDA DERECHA TRIANGULO CIRCULO X CUADRADO` (también
funcionan los nombres en inglés `UP DOWN LEFT RIGHT TRIANGLE CIRCLE CROSS SQUARE`), unidos con `+`, en mayúsculas o
minúsculas. Vacío = desactivado. Un nombre desconocido desactiva esa combinación en lugar de adivinar.

## Opciones por juego (triángulo)

Triángulo sobre un juego de PS2 abre su panel de opciones. Arriba / abajo eligen una fila, izquierda / derecha (o X)
la cambian, triángulo o círculo cierran y guardan. La ficha de arriba a la derecha muestra la partida más reciente del
juego y su icono 3D.

| Fila | Valores | Se guarda como |
|---|---|---|
| Video | Predeterminado, Nativo, 480p, 1080i | `video = nativo \| 480p \| 1080i` |
| Compatibilidad de video | No, 1, 2, 3 (se suma al modo de video forzado, así que solo se aplica con 480p o 1080i) | `compat = 1-3` |
| Memory card | Predeterminada, Virtual del juego, Virtual compartida, Física (ranura 1). Juegos de HD Loader: solo física | `mc = juego \| compartida \| fisica` |
| Lectura rápida (0), Lectura síncrona (2), Sin hooks de syscalls (3), Emular DVD-DL (5), Corregir buffer overrun (7) | Sí / No cada una | `gc = ` los modos `-gc` de Neutrino que estén activos, p. ej. `gc = 23` |

Lo que elijas va a `nuld/juegos.ini`: una sección por serial (con guion, p. ej. `[SLUS-20946]`) con solo las claves
que difieren de los valores predeterminados. Ejemplo:

```ini
[SLUS-21376]
video = 1080i
gc = 2
mc = fisica
```

## Otros archivos que escribe NULD

| Archivo | Qué es |
|---|---|
| `nuld/estado.ini` | La última vista (`[ui] vista`) |
| `nuld/ra/<serial>.txt` | El hash de RetroAchievements de cada juego, en caché |
| `nuld/red.elf` | La última aplicación descargada del servidor de casa |
| `launcher.txt` (raíz de la unidad) | El registro: orígenes, red, portadas, lanzamientos, actualizaciones |
