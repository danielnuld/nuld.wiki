# Home server

**English** · [Español](Home-Server-es) · [Português](Home-Server-pt)

Keep your ISOs on a Linux machine and play them over the cable. Two services run on the server:

- **udpfs** (`udpfs_server.py`, Neutrino's): serves the ISO data to the game, on UDP 62966.
- **nuld-catalog** ([`tools/nuld_catalog.py`](https://github.com/danielnuld/nuld/blob/master/tools/nuld_catalog.py)):
  the game list, covers, apps and virtual memory cards, over HTTP on TCP 18290.

Games from the catalog list instantly and keep covers, achievements and save icons, because the launcher reads the
list with its own network instead of mounting udpfs.

The release zip's `server/` folder has everything: `nuld_catalog.py`, `nuld_hash`, `udpfs_server.py`,
`nuld-catalog.service`, `udpfs.service` and `README.txt`.

## Setup

1. Put the ISOs in `<root>/DVD` (and `<root>/CD`). The units use `/srv/data/ps2` as `<root>`.
2. Copy the `server/` folder to the server as `~/nuld` and install both user services:

   ```sh
   cp -r server ~/nuld && cd ~/nuld
   mkdir -p ~/.config/systemd/user && cp *.service ~/.config/systemd/user/
   # edit --root in both units if your folder is not /srv/data/ps2
   systemctl --user daemon-reload
   systemctl --user enable --now udpfs nuld-catalog
   loginctl enable-linger $USER      # keep them running without a login
   ```

3. Allow **UDP 62966** (udpfs) and **TCP 18290** (catalog) in the firewall.
4. On the PS2, in `config.ini`:

   ```ini
   [juegos]
   origen = usb, udpfs
   servidor = <server IP>
   ```

5. Use a cable on both ends: udpfs does not survive WiFi packet loss.

Check what the PS2 will see with `curl http://<server>:18290/catalog`.

`nuld_hash` is a static x86_64 Linux binary; `nuld_catalog.py` needs only Python 3.

## The units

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

Options: `--root` (default `/srv/data/ps2`), `--port` (default 18290), `--tool` (the `nuld_hash` binary; default:
next to the script), `--cache` (default `~/.cache/nuld-catalog.json`), `--rescan` (seconds between scans for new
ISOs, default 60).

| Request | What it returns |
|---|---|
| `GET /catalog` | One tab-separated line per ISO under `<root>/DVD` and `<root>/CD`: path, size, serial, hash, title. Then the apps under `<root>/APPS` |
| `GET /app/<quoted path>` | An app's ELF (the launcher downloads it to `nuld/red.elf` and runs it) |
| `GET /art/<quoted name>` | A file of `<root>/ART`, OPL's art (see [Covers and art](Covers-and-Art)) |
| `POST /vmc/<name>` | Creates `<root>/VMC/<name>.bin`, an empty 8 MB card, if missing |
| `GET /vmc/<name>/list` | The card's root directory |
| `GET /vmc/<name>/file/<dir>/<file>` | One file of a save (for the save icon) |

The catalog is answered from its cache and never waits for a hash: a background thread hashes new or changed ISOs
(by path, size and modification time) with `nuld_hash`, and shows `-` until then. Apps follow OPL's layout: a loose
`.elf`, or a folder with `title.cfg` holding `title=` and `boot=`.

A card cut short (an incomplete write) is kept aside with a `.short-<date>` suffix and never deleted; a new one is
made in its place. A server that still has the shared card as `VMC/ORBIT.bin` gets it renamed to `VMC/NULD.bin`.

## nuld_hash

[`tools/nuld_hash.c`](https://github.com/danielnuld/nuld/blob/master/tools/nuld_hash.c) is the launcher's own ISO
and memory-card code built for Linux, so a catalog game has the same serial, RetroAchievements hash and virtual
card format as one read by the console.

```
nuld_hash hash <iso>              prints "<serial>\t<hash>"
nuld_hash vmc <file>              writes an empty, formatted 8 MB card
nuld_hash vmc-list <file>         the card's root, one entry per line
nuld_hash vmc-read <file> <D/f>   one file of the card, to stdout
```

Build it with `make nuld_hash` (see [Building](Building)).

## Updating the server

When a release says so, replace `nuld_catalog.py` and `nuld_hash` with the ones in the zip's `server/` and restart
the service:

```sh
systemctl --user restart nuld-catalog
```

An older catalog keeps working with a newer launcher; the newer features (save icons, apps, server covers) just do
not show. The service was called `orbit-catalog` before v1.2; it keeps working, as the protocol did not change.

## Without the catalog

Any udpfs server (Server2PS2...) works too: leave `[juegos] servidor` empty and set a fixed `[red] ip`. Its `DVD/`
and `CD/` folders are listed like any other source, without online covers or achievements.
