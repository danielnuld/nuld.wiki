# Memory cards

[English](Memory-Cards) · **Español** · [Português](Memory-Cards-pt)

Los juegos de PS2 iniciados con Neutrino pueden guardar en una **memory card virtual** (un archivo de imagen de
memory card de 8 MB) o en la **memory card física** de la ranura 1. Elige el modo predeterminado en
`[memorycard] modo`, en el asistente de configuración, o por juego con triángulo.

| Modo | Valor en `config.ini` | Dónde van las partidas |
|---|---|---|
| Virtual por juego (predeterminado) | `juego` | `VMC/<serial>.bin` en el dispositivo del propio juego, p. ej. `VMC/SLUS-21376.bin` |
| Virtual compartida | `compartida` | `VMC/NULD.bin` en el dispositivo del juego, una memory card para todos los juegos |
| Física | `fisica` | la memory card de la ranura 1 |

- Una memory card virtual se crea la primera vez que juegas el juego ("Creando memory card virtual (8 MB)", unos
  segundos).
- Neutrino la sirve como la memory card de la **ranura 1**.
- El formato es el que sirve `mc_emu` de Neutrino (8 MB, sin ECC); el código está en
  [`src/vmc.c`](https://github.com/danielnuld/nuld/blob/master/src/vmc.c).
- Memory cards que vienen de ORBIT: donde exista `VMC/ORBIT.bin`, se sigue usando como memory card compartida.

## Casos especiales

- **Los juegos de HD Loader** solo pueden usar la memory card física (las particiones de HD Loader son de solo
  lectura).
- **Los juegos en un MMCE** (SD2PSX, MemCard PRO 2) no reciben una memory card virtual de NULD: el MMCE cambia a su
  propia memory card para ese juego.
- **Cualquier MMCE en la consola** recibe el ID del juego en cada lanzamiento, sea cual sea el origen del juego, y
  cambia a la memory card de ese juego. Si quieres que las partidas vayan ahí en lugar de a la memory card virtual de
  la USB, pon la memory card del juego en `fisica` (triángulo), o `[memorycard] modo = fisica` para todos los juegos.
- **Los juegos del servidor de casa** tienen sus memory cards virtuales en el servidor, en `<root>/VMC/`; las crea el
  catálogo. Consulta [Servidor de casa](Home-Server-es).

## Iconos de partidas

La ficha del juego muestra la partida más reciente del juego y su icono 3D, leídos de la memory card que usa el juego:
la virtual, o la física de la ranura 1 cuando la eliges. Cuando cambias la memory card de un juego con triángulo, el
icono se vuelve a leer de la nueva memory card.

## El arrancador: BOOT/NULD.ELF

NULD escribe un pequeño programa, `BOOT/NULD.ELF`, en una memory card: una que ya tenga una carpeta `BOOT/` (OSDMenu,
FreeMcBoot), o si no, la primera que encuentre. Un aviso indica cuándo se escribió. La fila **Arrancador en** del
asistente de configuración elige la memory card (MC1 o MC2).

El arrancador hace falta porque después de Reiniciar desde el juego solo queda la ROM, así que la vuelta tiene que
empezar en una memory card. Activa la USB y ejecuta `mass0:/launcher.elf`; si no hay USB, la pide y reintenta por su
cuenta. También puede ser el autoarranque de FreeMcBoot o de OSDMenu. Código:
[`boot/boot.c`](https://github.com/danielnuld/nuld/blob/master/boot/boot.c).

- El launcher en sí solo se actualiza en la USB; el arrancador solo lo inicia.
- `BOOT/ORBIT.ELF` (el nombre de ORBIT hasta la v1.1) se mantiene actualizado donde exista, pero nunca se crea.
- El arrancador se instala cuando hay configurada una combinación de menú dentro del juego o de reinicio (`[igr] menu`
  está activada por defecto).
- Sin memory card no hay forma de volver desde un juego; el launcher sigue funcionando.

Consulta [Instalación](Installation-es#autoarranque-de-freemcboot-y-la-vuelta-desde-un-juego) para configurar
FreeMcBoot para que lo inicie.
