# Capas e arte

[English](Covers-and-Art) · [Español](Covers-and-Art-es) · **Português**

As capas ficam em `covers/` no dispositivo de onde o NULD inicia, no formato `.c16` próprio do NULD (RGB555, com
dithering já aplicado):

| Arquivo | Tamanho | Usado para |
|---|---|---|
| `covers/<serial>.c16` | 256 x 368 | a capa selecionada |
| `covers/<serial>_s.c16` | 184 x 264 | o carrossel e a lista |
| `covers/<serial>_h.c16` | metade do tamanho | a grade; feita pelo NULD a partir da grande na primeira vez |

`<serial>` é a forma com hífen, ex. `SLUS-21376`. Jogos de PS1 e aplicativos têm capas **quadradas** (256 x 256 e
184 x 184), como uma caixa de CD. Um aplicativo não tem serial, então as capas dele levam o nome do título que o NULD
mostra: `covers/<title>.c16` e `covers/<title>_s.c16`.

Um jogo sem capa ganha um cartão desenhado.

## De onde vêm as capas

Ao iniciar, para cada entrada que ainda não tem capa, o NULD tenta nesta ordem:

1. **A pasta `ART/` do OPL**, no dispositivo de onde o NULD inicia e no próprio dispositivo do jogo:
   `ART/SLUS_209.46_COV.png` ou `.jpg` para jogos, `ART/<ELF file>_COV.png` ou `.jpg` para aplicativos (por exemplo
   `ART/OPNPS2LD.ELF_COV.png`). PNGs transparentes são desenhados sobre o fundo do NULD.
2. **A pasta `ART/` do servidor da casa**, para jogos e aplicativos listados a partir do [catálogo](Home-Server-pt).
3. **A internet**, com `[portadas] descargar = si` (o padrão) e o cabo de rede conectado: capas de PS2 de
   [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers), capas de PS1 de xlenore/psx-covers, por HTTPS.

Cada imagem é decodificada, redimensionada e recebe dithering no console, e depois é salva como o par `.c16`, então as
próximas inicializações funcionam sem internet. Um jogo que pegou a capa de `ART/` não é baixado da internet. As capas
vão aparecendo na tela inicial conforme chegam.

O download de capas precisa da rede do launcher: ele não fica disponível enquanto o UDPBD ocupa o adaptador. Se você
vir "Sem DNS", defina `[red] dns = 1.1.1.1`.

## Fazendo capas num PC

[`tools/covers.py`](https://github.com/danielnuld/nuld/blob/master/tools/covers.py) (no zip da versão como
`tools/covers.py`) transforma arquivos PNG ou JPG no par `.c16`. Ele precisa de Python 3, numpy e Pillow.

```sh
python3 covers.py IN_DIR OUT_DIR              # SLUS-21376.png -> SLUS-21376.c16 + SLUS-21376_s.c16
python3 covers.py IN_DIR OUT_DIR --square     # jogos de PS1 e aplicativos
python3 covers.py IN_DIR OUT_DIR --no-dither  # arredondamento simples em vez de Floyd-Steinberg
```

Dê aos arquivos de entrada o nome do serial (`SLUS-21376.png`) para jogos, ou do título que o NULD mostra para
aplicativos. Copie os resultados para `covers/` na USB. Capas de aplicativos feitas com o `covers.py` antes da v1.2.13
precisam ser feitas de novo com `--square`.

O redimensionamento é Lanczos em luz linear, seguido de difusão de erro Floyd-Steinberg para os 32 níveis por canal
do framebuffer de 16 bits do PS2. Veja [Testing](Testing) para saber por quê.

[`tools/fetch_covers.py`](https://github.com/danielnuld/nuld/blob/master/tools/fetch_covers.py) faz o download num
PC: ele lê o serial de cada ISO numa USB, baixa a capa de xlenore/ps2-covers e grava o par em `<usb>/covers/`. As
capas que já existem são mantidas, a menos que se use `--force`.

```sh
python3 tools/fetch_covers.py USB_ROOT [--force]
```

## Ícones dos saves

Não são capas, mas aparecem na ficha de detalhes: o ícone 3D do save mais recente de cada jogo, lido do seu memory
card virtual (ou do memory card físico quando o jogo usa ele). Para jogos no servidor da casa, o catálogo entrega o
ícone. Veja [Memory cards](Memory-Cards-pt).
