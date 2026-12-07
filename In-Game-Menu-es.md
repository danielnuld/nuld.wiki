# Menú dentro del juego e IGR

[English](In-Game-Menu) · **Español** · [Português](In-Game-Menu-pt)

NULD incluye un fork de Neutrino (`third_party/neutrino-igr`, AFL-3.0) que añade un menú dentro del juego e In Game
Reset (IGR) a los juegos que inicia. La técnica de IGR está portada de Open PS2 Loader.

## Las combinaciones

Se configuran en la sección `[igr]` de `config.ini` (consulta [Configuración](Configuration-es#igr)):

| Clave | Predeterminado | Qué hace |
|---|---|---|
| `menu` | `L1+L2+R1+R2+START+SELECT` | Pausa el juego y abre el menú |
| `reiniciar` | vacío (desactivado) | Reinicia la consola al instante |
| `apagar` | `L1+L2+R1+R2+L3+R3` | Apaga la consola al instante |

Mantén presionados a la vez todos los botones de una combinación.

## El menú

El menú dibuja un recuadro sobre el juego en pausa con tres opciones: **Reiniciar**, **Apagar**, **Cancelar** (en el
idioma de `[ui] idioma`).

- Arriba / abajo mueven; X elige; círculo o START cancelan. El cursor empieza en Cancelar.
- Si no presionas nada durante 10 segundos, el menú se cierra solo y el juego sigue (un control cuya entrada no se
  lee ya no puede dejar un juego congelado).
- Cuando el juego no está dibujando, el menú espera un momento (hasta 2 segundos) antes de mostrarse.

## Reiniciar: de vuelta a NULD

Reiniciar arranca la consola como al encenderla. Para volver a NULD, FreeMcBoot tiene que iniciar automáticamente
`mc?:/BOOT/NULD.ELF`, el [arrancador](Memory-Cards-es#el-arrancador-bootnuldelf) que instala NULD. El asistente de
configuración lo deja listo ([Instalación](Installation-es#autoarranque-de-freemcboot-y-la-vuelta-desde-un-juego)).

## Requisitos y límites

- El menú y las combinaciones solo funcionan en juegos iniciados desde NULD con su propio `neutrino/neutrino.elf`.
  NULD comprueba ese archivo al arrancar; con la build oficial de Neutrino, los juegos arrancan sin ellos.
- Actualiza `neutrino/` junto con `launcher.elf` (el menú vive en `neutrino/modules/ee_core.elf`).
- Las notas de la versión indican que un adaptador 8BitDo con un DualSense seguía sin poder elegir una opción del
  menú (v1.2.4); un control con cable funciona.

## En el código

| Archivo | Qué es |
|---|---|
| [`third_party/neutrino-igr/igr.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/igr.c) | El hook del control y las combinaciones, portados de `padhook.c` de OPL |
| [`third_party/neutrino-igr/menu.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/menu.c) | El menú y el aviso de logro desbloqueado |
| [`third_party/neutrino-igr/patch_neutrino.py`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/patch_neutrino.py) | Cambios que se aplican a un checkout de Neutrino |
| [`tools/build_neutrino.sh`](https://github.com/danielnuld/nuld/blob/master/tools/build_neutrino.sh) | Compila el fork (consulta [Building](Building)) |

El fork añade estas opciones a `neutrino.elf`, que pasa el launcher: `-igr=<mask>` (combinación de reinicio),
`-igrmenu=<mask>`, `-igroff=<mask>`, `-igrexit=rom0:OSDSYS` (lo que ejecuta Reiniciar), `-igrlang=en|pt`, y
`-cfg=ra` con la lista de vigilancia de logros.
