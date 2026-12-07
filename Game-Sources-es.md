# Orígenes de juegos

[English](Game-Sources) · **Español** · [Português](Game-Sources-pt)

NULD busca ISOs de PS2 en las carpetas `DVD/` y `CD/` de cada origen indicado en `[juegos] origen` (separados por
comas), o marcado en la fila **Juegos desde** del asistente de configuración. La configuración, las portadas,
Neutrino, POPS y APPS siempre quedan en el dispositivo desde el que arranca NULD.

```ini
[juegos]
origen = usb, hdd, udpfs
```

SELECT muestra el estado de cada origen: cuántos juegos encontró, o por qué falló. El primer origen que no se pudo
activar también aparece en un aviso después de la pantalla de carga.

Los drivers y puntos de montaje están en [`src/sources.c`](https://github.com/danielnuld/nuld/blob/master/src/sources.c).

| Clave | Origen | Notas |
|---|---|---|
| `usb` | USB (`mass0:`) | FAT32 o exFAT. El predeterminado |
| `hdd` | Disco duro interno | Un disco exFAT/FAT, o un disco APA con particiones de HD Loader |
| `mx4sio` | MX4SIO (tarjeta SD en el puerto de memory card) | No junto con `mmce` |
| `ilink` | Disco iLink (FireWire) | |
| `mmce` | MMCE: SD2PSX, MemCard PRO 2 (`mmce0:` y `mmce1:`) | No junto con `mx4sio` |
| `udpbd` | Dispositivo de bloques UDPBD por la red | Necesita una IP fija en `[red] ip` |
| `udpfs` | udpfs por la red | Con `[juegos] servidor`: el catálogo de NULD. Sin él: cualquier servidor udpfs, hace falta IP fija |

## USB

La unidad desde la que arranca NULD. Cuando NULD corre desde un MMCE, `usb` convierte una USB en un origen de juegos
extra.

## Disco duro interno

`hdd` carga el driver ATA y monta el disco como `ata0:` cuando tiene una partición FAT/exFAT, con carpetas `DVD/` y
`CD/` como la USB. Si no la tiene, NULD comprueba si hay un disco APA y en su lugar muestra sus particiones de
**HD Loader** (particiones principales del tipo `0x1337`). Los juegos de HD Loader:

- se inician sin el arranque rápido de Neutrino (`-bsd=ata -bsdfs=hdl`);
- solo pueden usar la memory card física (HD Loader es de solo lectura);
- no tienen logros (no hay un archivo ISO del que calcular el hash).

## MX4SIO y MMCE

Los dos van en el SIO2 de la ranura 2, así que no funcionan juntos: con ambos en `origen`, NULD usa MX4SIO. Con NULD
corriendo desde un MMCE, MX4SIO no está disponible.

Cualquier MMCE (MemCard PRO 2, SD2PSX) recibe el ID del juego en cada lanzamiento, sea cual sea el origen del juego,
y cambia a la memory card de ese juego. Un juego guardado en el MMCE usa la memory card por juego del propio MMCE en
lugar de una memory card virtual de NULD. Para guardar en el MMCE en lugar de en la memory card virtual de la USB,
pon la memory card del juego en `fisica` (triángulo, o `[memorycard] modo = fisica` para todos los juegos). Consulta
[Memory cards](Memory-Cards-es).

## iLink

Carga `iLinkman` e `IEEE1394_bd_mini` y monta el disco como `ilink0:`.

## UDPBD

Usa los módulos `smap`, `ministack` y `udpbd` de Neutrino, de `neutrino/modules`. La pila de red de Neutrino no tiene
DHCP, así que UDPBD necesita una IP fija en `[red] ip`; NULD mantiene la IP de `bsd-udpbd.toml` de Neutrino igual a
esa. Mientras UDPBD ocupa el adaptador de red, la red propia del launcher (portadas, logros, actualizaciones) no está
disponible.

## udpfs y el servidor de casa

Dos maneras:

- **Con el catálogo de NULD** (`[juegos] servidor = <IP del servidor>`): los juegos se listan desde el catálogo del
  servidor por HTTP, así que aparecen al instante y conservan portadas, logros e iconos de partidas. Sus memory cards
  virtuales viven en el servidor. También se listan las aplicaciones del servidor. Configuración:
  [Servidor de casa](Home-Server-es).
- **Sin catálogo** (`servidor` vacío): cualquier servidor udpfs de la red (Server2PS2...) se monta como `udpfs:` y
  sus carpetas `DVD/` y `CD/` se listan como cualquier otro origen. Necesita una IP fija en `[red] ip`, y no hay
  portadas ni logros por red.

Usa cable en los dos extremos: udpfs no sobrevive a la pérdida de paquetes del WiFi. Desde la v1.2.13, un juego en un
servidor udpfs intenta encontrar de nuevo el servidor (durante hasta un minuto aproximadamente) tras perder la
conexión; las notas de la versión dicen que esto aún no se había probado en una consola.

## Discos, juegos de PS1 y aplicaciones

Estos no son orígenes de `origen`; siempre se listan:

- **El disco de la unidad**: la primera entrada. Los discos de PS2 arrancan con la BIOS (`rom0:PS2LOGO`), los de PS1
  con `rom0:PS1DRV`.
- **Juegos de PS1**: archivos `.VCD` de POPStarter en `mass0:/POPS/`, con `POPSTARTER.ELF` y `POPS_IOX.PAK` en la
  misma carpeta. Solo desde una USB.
- **Aplicaciones**: `APPS/` en el dispositivo desde el que arranca NULD, como un `.elf` suelto o una carpeta con
  `title.cfg` (`title=`, `boot=`). Las aplicaciones de la carpeta `APPS/` del servidor de casa se descargan a
  `nuld/red.elf` y se ejecutan desde ahí; solo se descarga el ELF, así que una aplicación que lee otros archivos de su
  carpeta tiene que seguir estando en la USB.

## Límites

- Hasta 1024 entradas.
- Neutrino admite unos 255 bytes de argumentos en total. Una ruta de ISO muy larga hace que el lanzamiento falle con
  "Nombre del ISO demasiado largo para Neutrino: acórtalo".
- Un ISO sin serial en `SYSTEM.CNF` y sin prefijo de nombre al estilo de OPL (`SLUS_209.46.Title.iso`) se omite.
