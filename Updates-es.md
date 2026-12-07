# Actualizaciones

[English](Updates) · **Español** · [Português](Updates-pt)

Desde la v1.1 NULD se actualiza solo por la red.

## Para usuarios

- Con `[actualizaciones] buscar = si` (el valor predeterminado) y el cable de red conectado, NULD busca una versión
  más nueva al arrancar. Un aviso dice "NULD vX disponible: START para actualizar".
- START abre el asistente de configuración con **Actualizar NULD a vX** como primera fila. X la instala y muestra lo
  que se hizo con cada archivo; X otra vez inicia el NULD nuevo.
- Cada archivo se descarga y se comprueba contra un manifiesto firmado con la clave de las versiones **antes** de
  reemplazar nada. Solo se descargan los archivos que cambiaron. El cambio es todo o nada, y los archivos viejos se
  guardan como `<archivo>.old`.
- Para desactivarlo: `[actualizaciones] buscar = no`.
- Lo que pasó queda escrito en `launcher.txt` (`nuld update: ...`).

La actualización cubre los archivos propios de NULD: `launcher.elf`, `neutrino/neutrino.elf`,
`neutrino/modules/ee_core.elf`, `neutrino/modules/raagent.irx` y `neutrino/modules/udpfs_fhi.irx`. Los archivos del
servidor de casa (`nuld_catalog.py`, `nuld_hash`) se actualizan a mano
([Servidor de casa](Home-Server-es#actualizar-el-servidor)).

Para actualizar a mano, copia `launcher.elf` **y** `neutrino/` del zip de la versión encima de los de tu unidad.

## Cómo funciona

1. El launcher descarga `update.txt` y `update.sig` de
   `https://github.com/danielnuld/nuld/releases/latest/download/`, es decir, de la última versión **publicada**.
2. `update.sig` es una firma ECDSA P-256 (DER, sobre SHA-256) de `update.txt`. El launcher la verifica con la clave
   pública que lleva integrada ([`src/update_sig.c`](https://github.com/danielnuld/nuld/blob/master/src/update_sig.c),
   la misma clave que [`tools/update-key.pub.pem`](https://github.com/danielnuld/nuld/blob/master/tools/update-key.pub.pem)).
   Un manifiesto sin firma o mal firmado se ignora.
3. Si la versión del manifiesto es más nueva que el `NULD_VERSION` en ejecución, aparece el aviso.
4. Al instalar, cada archivo de la lista se descarga, se comprueba su tamaño y su SHA-256, se escribe como
   `<archivo>.new`, y solo cuando están todos, los viejos se renombran a `.old` y los nuevos ocupan su lugar.

`update.txt` se ve así:

```
version = v1.3
file = launcher.elf launcher.elf <size> <sha256>
file = ee_core.elf neutrino/modules/ee_core.elf <size> <sha256>
...
```

Lo escribe y lo firma [`tools/make_update.py`](https://github.com/danielnuld/nuld/blob/master/tools/make_update.py);
los archivos son assets sueltos de la release de GitHub, junto al zip.

**Publicar una versión llega a todas las consolas** que buscan actualizaciones. Por eso la CI solo deja un borrador y
una persona lo publica. Consulta [Release process](Release-Process).

Código: [`src/selfupd.c`](https://github.com/danielnuld/nuld/blob/master/src/selfupd.c) (búsqueda e instalación),
[`src/update.c`](https://github.com/danielnuld/nuld/blob/master/src/update.c) (lectura del manifiesto).

## Pantalla negra después de la pantalla de carga (v1.2.8)

La v1.2.8 podía colgarse al arrancar cuando GitHub dejaba de responder durante la búsqueda de actualizaciones.
Corregido en la v1.2.11 (las lecturas HTTPS se rinden tras 8 segundos de silencio). Si te quedaste en la v1.2.8: pon
`[actualizaciones] buscar = no` en `nuld/config.ini` en la USB, arranca, actualiza a mano y luego vuelve a ponerlo.
