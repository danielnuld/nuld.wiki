# Instalación

[English](Installation) · **Español** · [Português](Installation-pt)

## Qué trae el zip de la versión

El [zip de la versión](https://github.com/danielnuld/nuld/releases/latest) (`NULD-vX.zip`, generado por
[`tools/make_release.py`](https://github.com/danielnuld/nuld/blob/master/tools/make_release.py)) contiene:

| Ruta | Qué es |
|---|---|
| `launcher.elf` | NULD |
| `neutrino/` | Neutrino (la build oficial de desarrollo) con `neutrino.elf`, `modules/ee_core.elf`, `modules/raagent.irx` y `modules/udpfs_fhi.irx` de NULD encima |
| `DVD/`, `CD/` | carpetas vacías para tus ISOs |
| `server/` | el servidor de juegos de casa: `nuld_catalog.py`, `nuld_hash`, `udpfs_server.py`, unidades de systemd, `README.txt` (consulta [Servidor de casa](Home-Server-es)); va en el servidor, no en la USB |
| `tools/covers.py` | convierte tus propias imágenes en portadas (consulta [Portadas y arte](Covers-and-Art-es)) |
| `QUICKSTART.txt`, `LICENSE` | |

## La USB

Copia `launcher.elf`, `neutrino/`, `DVD/` y `CD/` a la raíz de una USB en FAT32 o exFAT. FAT32 no admite archivos de
más de 4 GB: usa exFAT para ISOs grandes.

```
Raíz de la USB
├── launcher.elf
├── neutrino/     el cargador, con el menú dentro del juego y el agente de logros de NULD
├── DVD/          ISOs de DVD de PS2
├── CD/           ISOs de CD de PS2
├── POPS/         juegos de PS1 (.VCD de POPStarter), opcional
├── APPS/         archivos .ELF de homebrew, opcional
├── ART/          arte de portadas al estilo de OPL, opcional
├── covers/       lo escribe NULD: las portadas que descarga o convierte
├── VMC/          lo escribe NULD: memory cards virtuales de los juegos de esta unidad
├── nuld/         lo escribe NULD: config.ini, juegos.ini, estado.ini, ra/, themes/
└── launcher.txt  lo escribe NULD: el registro
```

- **Juegos de PS2**: archivos `.iso` en `DVD/` (los juegos en CD, en `CD/`). NULD lee el serial de cada ISO de su
  `SYSTEM.CNF`, o de un nombre al estilo de OPL (`SLUS_209.46.God of War.iso`). Un ISO sin ninguno de los dos se
  omite.
- **Juegos de PS1**: archivos `.VCD` de POPStarter en `POPS/`, junto con `POPSTARTER.ELF` y `POPS_IOX.PAK` (los pones
  tú). Los juegos de PS1 solo funcionan con NULD en una USB.
- **Aplicaciones**: un `.elf` suelto en `APPS/`, o una carpeta en `APPS/` con un `title.cfg` que tenga las líneas
  `title=` y `boot=` (la estructura de OPL).

Se muestran hasta 1024 entradas.

## Primer arranque

1. En la PS2, inicia `mass0:/launcher.elf` desde uLaunchELF o FreeMcBoot.
2. NULD escribe `mass0:/nuld/config.ini` con todos los ajustes, comentados, y el **asistente de configuración** se
   abre solo. START lo vuelve a abrir cuando quieras. Sus filas:
   - **Idioma**: Español, English, Português.
   - **Tema**: se muestra al instante detrás del panel.
   - **Juegos desde**: casillas para USB, HDD, MX4SIO, ILINK, MMCE, UDPBD, UDPFS.
   - **Memory card**: virtual por juego, virtual compartida o física.
   - **Vídeo**: nativo, 480p o 1080i para los juegos.
   - **Red**: DHCP, o la IP fija que ya esté escrita en `config.ini` (el asistente no permite escribir una IP;
     para eso edita `[red] ip`).
   - **Arrancador en**: la memory card (MC1 o MC2) que recibe `BOOT/NULD.ELF`.
   - **FreeMcBoot**: cómo inicia FreeMcBoot 1.966 a NULD (ver abajo).
   - **Guardar**.
3. Izquierda / derecha cambian una fila, X marca o desmarca la casilla de un origen, círculo o START cierran sin
   guardar. Al guardar se aplican al instante el idioma, el tema, la memory card y el video; NULD solo se reinicia si
   cambiaron los orígenes de juegos o la red.
4. Elige un juego y presiona X.

El [video de configuración](https://youtu.be/eqTNBGMIEXo) muestra todo el proceso.

## Autoarranque de FreeMcBoot y la vuelta desde un juego

NULD instala un pequeño arrancador, `BOOT/NULD.ELF`, en una memory card (una que ya tenga una carpeta `BOOT/`, o si
no, la primera que encuentre). El arrancador activa la USB y ejecuta `mass0:/launcher.elf`; sin la USB lo avisa y
sigue reintentando. Consulta [`boot/boot.c`](https://github.com/danielnuld/nuld/blob/master/boot/boot.c).

La fila **FreeMcBoot** del asistente edita `mc?:/SYS-CONF/FREEMCB.CNF` en la memory card para que FreeMcBoot 1.966
inicie `mc?:/BOOT/NULD.ELF`:

- **Autoarranque**,
- **un botón** (R1, L1, R2, L2, Triángulo, Círculo, Cuadrado, X, Start o Select), o
- **una entrada en el menú de FMCB** llamada NULD.

Los demás ajustes de FMCB quedan como estaban, y el archivo original se guarda como `FREEMCB.CNF.bak` (se conserva
el primer original). "Sin cambios" no toca el archivo.

Con FMCB iniciando el arrancador automáticamente, **Reiniciar** en el [menú dentro del juego](In-Game-Menu-es)
reinicia la consola directo de vuelta a NULD.

## Desde un MMCE en vez de una USB

En un SD2PSX o MemCard PRO 2, copia los mismos archivos a la SD de la tarjeta e inicia `mmce0:/launcher.elf` (apunta
el autoarranque de FMCB directo a él). La configuración, las portadas, las aplicaciones y Neutrino viven en la
tarjeta; una USB pasa a ser un origen de juegos extra y opcional. Los juegos de PS1 siguen necesitando NULD en una
USB, y MX4SIO no se puede usar a la vez. El arrancador siempre inicia `mass0:/launcher.elf`, así que para volver
desde un juego apunta FMCB al propio `mmce0:/launcher.elf`.

## Si vienes de ORBIT

No hay que hacer nada a mano. En el primer arranque NULD:

- mueve `orbit/` a `nuld/` (config.ini, opciones por juego, datos de logros); si la unidad no puede moverla, la usa
  donde está;
- instala `BOOT/NULD.ELF` y mantiene actualizado `BOOT/ORBIT.ELF` donde exista, para que un autoarranque de FMCB que
  apunte al nombre viejo siga funcionando (el asistente puede apuntarlo al nuevo);
- sigue usando `VMC/ORBIT.bin` como memory card virtual compartida si tienes una.

ORBIT v1.1 puede actualizarse solo a NULD ([Actualizaciones](Updates-es)). Desde versiones anteriores, copia
`launcher.elf` **y** `neutrino/` encima de los de tu unidad.

## Actualizar a mano

Copia `launcher.elf` **y** `neutrino/` del zip encima de los de tu unidad. Tu carpeta `nuld/`, las portadas y las
memory cards virtuales quedan como están.
