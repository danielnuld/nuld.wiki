# Solución de problemas

[English](Troubleshooting) · **Español** · [Português](Troubleshooting-pt)

Lo primero que hay que mirar:

- **SELECT** en la pantalla principal muestra cada origen de juegos (juegos encontrados, o por qué falló) y la red.
- **`launcher.txt`** en la raíz de la unidad desde la que arranca NULD registra cada arranque: los orígenes, la red,
  las portadas, los logros, la búsqueda de actualizaciones y los argumentos exactos de cada lanzamiento.

## Pantalla

**Pantalla negra en un televisor CRT.** El menú es 720p, que un CRT muestra en negro. Presiona **L2+R2** a la vez
(funciona sin ver la pantalla) para cambiar el menú a 480i (576i en consolas PAL); se guarda como `[video] pantalla`.
En 480i los juegos también van por defecto en su modo de video nativo.

**Pantalla negra con un juego.** Prueba 480p en lugar de nativo con triángulo, o un modo de compatibilidad. El modo de
video "Nativo" puede dar pantalla negra con algunos televisores HD: en ese caso, deja el 480p predeterminado.

**Pantalla negra después de la pantalla de carga, en cada arranque (v1.2.8).** Pon `[actualizaciones] buscar = no` en
`nuld/config.ini`, arranca, actualiza a mano y luego vuelve a ponerlo. Corregido en la v1.2.11.

**Un juego no arranca con el logo de PlayStation 2 activado.** Un juego de otra región que la consola (PAL en NTSC o
al revés) puede no arrancar con `[juegos] logo = si`: vuelve a ponerlo en `no`.

## Juegos

**Un origen no muestra juegos.** SELECT lista cada origen y por qué falló. Causas comunes:

- Los ISOs no están en `DVD/` o `CD/` en la raíz del dispositivo.
- Un ISO sin serial en `SYSTEM.CNF` y sin nombre al estilo de OPL (`SLUS_209.46.Title.iso`) se omite.
- Un archivo de más de 4 GB en FAT32: formatea la unidad como exFAT.
- `mx4sio` y `mmce` juntos: solo se usa MX4SIO. MX4SIO no funciona con NULD corriendo desde un MMCE.
- UDPBD, o udpfs sin catálogo: necesitan una IP fija en `[red] ip` ("UDPBD / UDPFS sin catálogo necesitan una IP
  fija en [red] ip"). "No respondió el servidor UDPFS (la PS2 es <ip>, misma red?)" significa que no se encontró el
  servidor.
- Una palabra desconocida en `[juegos] origen`: NULD vuelve a la USB y lo avisa.

**"Falta Neutrino: cópialo a la carpeta neutrino/".** `neutrino/neutrino.elf` no está en la unidad desde la que
arranca NULD. Copia la carpeta `neutrino/` del zip.

**"Nombre del ISO demasiado largo para Neutrino: acórtalo".** Neutrino admite unos 255 bytes de argumentos en total;
cambia el nombre del ISO.

**"Faltan POPSTARTER.ELF y POPS_IOX.PAK en mass0:/POPS/".** Los juegos de PS1 necesitan los dos archivos en `POPS/`
en la USB.

**"No se pudo crear la memory card virtual".** El dispositivo del juego no tiene espacio para una memory card de 8 MB
o no se puede escribir en él.

**Los juegos del servidor de casa se congelan o fallan.** Usa cable en los dos extremos; udpfs no sobrevive a la
pérdida de paquetes del WiFi. Comprueba `curl http://<servidor>:18290/catalog` y el firewall (UDP 62966, TCP 18290).
Consulta [Servidor de casa](Home-Server-es).

## Portadas

**No hay portadas.** Revisa el cable y `[portadas] descargar = si`. La línea que aparece después de la pantalla de
carga y `launcher.txt` dicen qué paso falló.

- **"SIN DNS"**: pon `[red] dns = 1.1.1.1`.
- Con UDPBD en uso, la red del launcher no está disponible ("el adaptador es de UDPBD"), así que no se descarga nada.
- Un juego cuya portada no está en la colección de xlenore se queda con la tarjeta dibujada; haz una con `covers.py`
  ([Portadas y arte](Covers-and-Art-es)).

## Logros

- **"Logros: sin servidor"**: el cliente xeRAbora no respondió. Asegúrate de que corre en la misma red y pon su IP en
  `[logros] servidor`.
- **"Logros: sin red"**: no hay cable, o no hay dirección.
- Usa xeRAbora **v0.1.0-alpha.9**, la versión con la que se prueba NULD.
- Los juegos de HD Loader, los discos, los juegos de PS1 y las aplicaciones no tienen logros.

Consulta [Logros](Achievements-es).

## Menú dentro del juego

- El menú y las combinaciones necesitan el `neutrino/` de NULD (actualízalo junto con `launcher.elf`).
- **Reiniciar no vuelve a NULD**: FreeMcBoot tiene que iniciar automáticamente `mc?:/BOOT/NULD.ELF`; configúralo en la
  fila FreeMcBoot del asistente de configuración. Con NULD corriendo desde un MMCE: apunta el autoarranque de FMCB a
  `mmce0:/launcher.elf`.
- Un adaptador 8BitDo con un DualSense no podía elegir una opción del menú (notas de la v1.2.4); el menú se cierra
  solo tras 10 segundos sin entrada. Un control con cable funciona.

## Configuración

**Un ajuste no tiene efecto.** Algunos solo se leen al arrancar: los orígenes de juegos y la red. El asistente de
configuración reinicia NULD cuando los cambias. Los cambios hechos a mano en `config.ini` se aplican en el siguiente
arranque.

**Reportar un problema.** Abre un [issue](https://github.com/danielnuld/nuld/issues) con tu versión de NULD, el
modelo de consola, el origen del juego y las líneas relevantes de `launcher.txt`.
