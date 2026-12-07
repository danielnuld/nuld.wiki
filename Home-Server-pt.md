# Servidor da casa

[English](Home-Server) · [Español](Home-Server-es) · **Português**

Guarde seus ISOs numa máquina Linux e jogue-os pelo cabo. Dois serviços rodam no servidor:

- **udpfs** (`udpfs_server.py`, do Neutrino): entrega os dados do ISO ao jogo, na UDP 62966.
- **nuld-catalog** ([`tools/nuld_catalog.py`](https://github.com/danielnuld/nuld/blob/master/tools/nuld_catalog.py)):
  a lista de jogos, capas, aplicativos e memory cards virtuais, por HTTP na TCP 18290.

Os jogos do catálogo aparecem na hora e mantêm capas, conquistas e ícones dos saves, porque o launcher lê a lista com
a sua própria rede em vez de montar o udpfs.

A pasta `server/` do zip da versão tem tudo: `nuld_catalog.py`, `nuld_hash`, `udpfs_server.py`,
`nuld-catalog.service`, `udpfs.service` e `README.txt`.

## Configuração

1. Coloque os ISOs em `<root>/DVD` (e `<root>/CD`). As unidades usam `/srv/data/ps2` como `<root>`.
2. Copie a pasta `server/` para o servidor como `~/nuld` e instale os dois serviços de usuário:

   ```sh
   cp -r server ~/nuld && cd ~/nuld
   mkdir -p ~/.config/systemd/user && cp *.service ~/.config/systemd/user/
   # edite --root nas duas unidades se a sua pasta não for /srv/data/ps2
   systemctl --user daemon-reload
   systemctl --user enable --now udpfs nuld-catalog
   loginctl enable-linger $USER      # mantém os serviços rodando sem login
   ```

3. Libere **UDP 62966** (udpfs) e **TCP 18290** (catálogo) no firewall.
4. No PS2, no `config.ini`:

   ```ini
   [juegos]
   origen = usb, udpfs
   servidor = <IP do servidor>
   ```

5. Use cabo nas duas pontas: o udpfs não aguenta a perda de pacotes do WiFi.

Confira o que o PS2 vai ver com `curl http://<server>:18290/catalog`.

`nuld_hash` é um binário estático para Linux x86_64; o `nuld_catalog.py` só precisa de Python 3.

## As unidades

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

Opções: `--root` (padrão `/srv/data/ps2`), `--port` (padrão 18290), `--tool` (o binário `nuld_hash`; padrão: ao lado
do script), `--cache` (padrão `~/.cache/nuld-catalog.json`), `--rescan` (segundos entre buscas por ISOs novos,
padrão 60).

| Requisição | O que retorna |
|---|---|
| `GET /catalog` | Uma linha separada por tabulações para cada ISO em `<root>/DVD` e `<root>/CD`: caminho, tamanho, serial, hash, título. Depois, os aplicativos em `<root>/APPS` |
| `GET /app/<quoted path>` | O ELF de um aplicativo (o launcher o baixa para `nuld/red.elf` e o roda) |
| `GET /art/<quoted name>` | Um arquivo de `<root>/ART`, a arte do OPL (veja [Capas e arte](Covers-and-Art-pt)) |
| `POST /vmc/<name>` | Cria `<root>/VMC/<name>.bin`, um memory card vazio de 8 MB, se não existir |
| `GET /vmc/<name>/list` | O diretório raiz do memory card |
| `GET /vmc/<name>/file/<dir>/<file>` | Um arquivo de um save (para o ícone do save) |

O catálogo responde a partir do seu cache e nunca espera por um hash: uma thread em segundo plano calcula com o
`nuld_hash` o hash dos ISOs novos ou alterados (por caminho, tamanho e data de modificação) e mostra `-` até lá. Os
aplicativos seguem a organização do OPL: um `.elf` solto, ou uma pasta com `title.cfg` contendo `title=` e `boot=`.

Um memory card truncado (uma gravação incompleta) é guardado à parte com o sufixo `.short-<date>` e nunca é apagado;
um novo é criado no lugar dele. Num servidor que ainda tem o memory card compartilhado como `VMC/ORBIT.bin`, ele é
renomeado para `VMC/NULD.bin`.

## nuld_hash

[`tools/nuld_hash.c`](https://github.com/danielnuld/nuld/blob/master/tools/nuld_hash.c) é o próprio código de ISO e
de memory card do launcher compilado para Linux, para que um jogo do catálogo tenha o mesmo serial, o mesmo hash do
RetroAchievements e o mesmo formato de memory card virtual que um lido pelo console.

```
nuld_hash hash <iso>              prints "<serial>\t<hash>"
nuld_hash vmc <file>              writes an empty, formatted 8 MB card
nuld_hash vmc-list <file>         the card's root, one entry per line
nuld_hash vmc-read <file> <D/f>   one file of the card, to stdout
```

Compile-o com `make nuld_hash` (veja [Building](Building)).

## Atualizando o servidor

Quando uma versão pedir, substitua `nuld_catalog.py` e `nuld_hash` pelos que estão em `server/` no zip e reinicie o
serviço:

```sh
systemctl --user restart nuld-catalog
```

Um catálogo mais antigo continua funcionando com um launcher mais novo; os recursos mais novos (ícones dos saves,
aplicativos, capas do servidor) apenas não aparecem. O serviço se chamava `orbit-catalog` antes da v1.2; ele continua
funcionando, já que o protocolo não mudou.

## Sem o catálogo

Qualquer servidor udpfs (Server2PS2...) também funciona: deixe `[juegos] servidor` vazio e defina um `[red] ip` fixo.
As pastas `DVD/` e `CD/` dele são listadas como qualquer outra origem, sem capas nem conquistas pela rede.
