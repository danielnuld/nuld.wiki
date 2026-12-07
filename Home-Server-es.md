# Servidor de casa

[English](Home-Server) · **Español** · [Português](Home-Server-pt)

Guarda tus ISOs en una máquina Linux y juégalos por cable. En el servidor corren dos servicios:

- **udpfs** (`udpfs_server.py`, el de Neutrino): sirve los datos del ISO al juego, en UDP 62966.
- **nuld-catalog** ([`tools/nuld_catalog.py`](https://github.com/danielnuld/nuld/blob/master/tools/nuld_catalog.py)):
  la lista de juegos, las portadas, las aplicaciones y las memory cards virtuales, por HTTP en TCP 18290.

Los juegos del catálogo aparecen al instante y conservan portadas, logros e iconos de partidas, porque el launcher lee
la lista con su propia red en lugar de montar udpfs.

La carpeta `server/` del zip de la versión trae todo: `nuld_catalog.py`, `nuld_hash`, `udpfs_server.py`,
`nuld-catalog.service`, `udpfs.service` y `README.txt`.

## Configuración

1. Pon los ISOs en `<root>/DVD` (y `<root>/CD`). Las unidades usan `/srv/data/ps2` como `<root>`.
2. Copia la carpeta `server/` al servidor como `~/nuld` e instala los dos servicios de usuario:

   ```sh
   cp -r server ~/nuld && cd ~/nuld
   mkdir -p ~/.config/systemd/user && cp *.service ~/.config/systemd/user/
   # edita --root en las dos unidades si tu carpeta no es /srv/data/ps2
   systemctl --user daemon-reload
   systemctl --user enable --now udpfs nuld-catalog
   loginctl enable-linger $USER      # que sigan corriendo sin iniciar sesión
   ```

3. Permite **UDP 62966** (udpfs) y **TCP 18290** (catálogo) en el firewall.
4. En la PS2, en `config.ini`:

   ```ini
   [juegos]
   origen = usb, udpfs
   servidor = <IP del servidor>
   ```

5. Usa cable en los dos extremos: udpfs no sobrevive a la pérdida de paquetes del WiFi.

Comprueba lo que verá la PS2 con `curl http://<servidor>:18290/catalog`.

`nuld_hash` es un binario estático de Linux x86_64; `nuld_catalog.py` solo necesita Python 3.

## Las unidades

`nuld-catalog.service`:

```ini
[Unit]
Description=NULD game catalog for the PS2 launcher
After=network-online.target

[Service]
Environment=PYTHONUNBUFFERED=1
ExecStart=/usr/bin/python3 %h/nuld/nuld_catalog.py --root /srv/data/ps2 --port 18290
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

`udpfs.service`:

```ini
[Unit]
Description=UDPFS server for the PS2 (Neutrino)
After=network-online.target

[Service]
Environment=PYTHONUNBUFFERED=1
ExecStart=/usr/bin/python3 %h/nuld/udpfs_server.py --root-dir /srv/data/ps2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

## nuld_catalog.py

Opciones: `--root` (predeterminado `/srv/data/ps2`), `--port` (predeterminado 18290), `--tool` (el binario
`nuld_hash`; predeterminado: junto al script), `--cache` (predeterminado `~/.cache/nuld-catalog.json`), `--rescan`
(segundos entre búsquedas de ISOs nuevos, predeterminado 60).

| Petición | Qué devuelve |
|---|---|
| `GET /catalog` | Una línea separada por tabuladores por cada ISO bajo `<root>/DVD` y `<root>/CD`: ruta, tamaño, serial, hash, título. Después, las aplicaciones bajo `<root>/APPS` |
| `GET /app/<ruta codificada>` | El ELF de una aplicación (el launcher lo descarga a `nuld/red.elf` y lo ejecuta) |
| `GET /art/<nombre codificado>` | Un archivo de `<root>/ART`, el arte de OPL (consulta [Portadas y arte](Covers-and-Art-es)) |
| `POST /vmc/<nombre>` | Crea `<root>/VMC/<nombre>.bin`, una memory card vacía de 8 MB, si no existe |
| `GET /vmc/<nombre>/list` | El directorio raíz de la memory card |
| `GET /vmc/<nombre>/file/<dir>/<archivo>` | Un archivo de una partida (para el icono de la partida) |

El catálogo responde desde su caché y nunca espera a un hash: un hilo en segundo plano calcula con `nuld_hash` el
hash de los ISOs nuevos o modificados (por ruta, tamaño y fecha de modificación), y muestra `-` mientras tanto. Las
aplicaciones siguen la estructura de OPL: un `.elf` suelto, o una carpeta con `title.cfg` que tenga `title=` y
`boot=`.

Una memory card incompleta (una escritura a medias) se aparta con el sufijo `.short-<fecha>` y nunca se borra; en su
lugar se crea una nueva. Un servidor que todavía tenga la memory card compartida como `VMC/ORBIT.bin` la renombra a
`VMC/NULD.bin`.

## nuld_hash

[`tools/nuld_hash.c`](https://github.com/danielnuld/nuld/blob/master/tools/nuld_hash.c) es el propio código de ISO y
de memory card del launcher compilado para Linux, así que un juego del catálogo tiene el mismo serial, el mismo hash
de RetroAchievements y el mismo formato de memory card virtual que uno leído por la consola.

```
nuld_hash hash <iso>              imprime "<serial>\t<hash>"
nuld_hash vmc <file>              escribe una memory card de 8 MB vacía y formateada
nuld_hash vmc-list <file>         la raíz de la memory card, una entrada por línea
nuld_hash vmc-read <file> <D/f>   un archivo de la memory card, a stdout
```

Compílalo con `make nuld_hash` (consulta [Building](Building)).

## Actualizar el servidor

Cuando una versión lo indique, reemplaza `nuld_catalog.py` y `nuld_hash` por los de la carpeta `server/` del zip y
reinicia el servicio:

```sh
systemctl --user restart nuld-catalog
```

Un catálogo más viejo sigue funcionando con un launcher más nuevo; las funciones nuevas (iconos de partidas,
aplicaciones, portadas del servidor) simplemente no aparecen. El servicio se llamaba `orbit-catalog` antes de la
v1.2; sigue funcionando, porque el protocolo no cambió.

## Sin el catálogo

Cualquier servidor udpfs (Server2PS2...) también funciona: deja `[juegos] servidor` vacío y pon una `[red] ip` fija.
Sus carpetas `DVD/` y `CD/` se listan como cualquier otro origen, sin portadas ni logros por red.
