# Configuração

[English](Configuration) · [Español](Configuration-es) · **Português**

As opções do NULD ficam em `nuld/config.ini`, no dispositivo de onde o NULD inicia (`mass0:/nuld/config.ini`, ou o
cartão SD do MMCE). O arquivo é gravado na primeira inicialização a partir de um modelo comentado em
[`src/config.c`](https://github.com/danielnuld/nuld/blob/master/src/config.c), e lido ao iniciar. O
[assistente de configuração](Installation-pt#primeira-inicialização) (START) edita as chaves principais para você, e a aba CELULAR
deixa um celular ou PC editar todas: veja [Configuração web](Web-Config-pt).

As chaves ficam em espanhol em todos os idiomas. Os comentários seguem `[ui] idioma`: quando você muda o idioma, um
arquivo que o NULD gravou é reescrito no novo idioma, com todos os valores mantidos. Um arquivo que você escreveu do
zero não é alterado. As linhas que começam com `;` são comentários.

## Botões

| Botão | O que faz |
|---|---|
| Esquerda / direita (cima / baixo na grade e na lista) | Percorrem a biblioteca. Na lista, esquerda / direita pulam 8 linhas |
| L1 / R1 | Filtro: tudo, favoritos, PS2, PS1, apps (filtros sem nada são pulados) |
| Quadrado | Muda a vista: carrossel, grade, lista (lembrada em `nuld/estado.ini`) |
| Triângulo | Opções por jogo (jogos de PS2) |
| Círculo | As conquistas do jogo, quando ele tem um conjunto |
| X | Jogar |
| START | O assistente de configuração |
| SELECT | Estado: cada origem de jogos (jogos encontrados, ou por que falhou), a rede, os tempos de quadro |
| L2 + R2 juntos | Alternam o menu entre 720p e 480i para uma TV CRT. Funciona sem imagem, e fica salvo |

## config.ini, seção por seção

Os valores padrão são os do modelo.

### `[ui]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `idioma` | `es`, `en`, `pt` | `es` | Idioma da interface, do menu dentro do jogo e dos comentários do arquivo |
| `tema` | `torres`, `nuld`, `cristal`, `aurora`, `liquid`, `onda`, `orbit`, `techstep`, `wireframe`, `neuro`, `fosforo`, `papel`, ou o nome de uma pasta em `nuld/themes` | `torres` | O [tema](Themes-pt). Se o tema indicado não existir, o NULD inicia com Torres |

### `[juegos]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `origen` | separados por vírgulas: `usb`, `hdd`, `mx4sio`, `ilink`, `mmce`, `udpbd`, `udpfs` | `usb` | Onde procurar jogos de PS2 (pastas `DVD/` e `CD/`). `hdd` é o disco interno, exFAT ou HD Loader. Um valor desconhecido volta para `usb`, com um aviso. Veja [Origens de jogos](Game-Sources-pt) |
| `servidor` | um IP, ou vazio | vazio | udpfs: o IP de um servidor de jogos rodando `nuld_catalog.py`. Vazio = qualquer servidor udpfs da rede, usando o IP fixo de `[red]`, sem capas nem conquistas pela rede |
| `logo` | `si`, `no` | `no` | `si` mostra o logo do PlayStation 2 antes de cada jogo, como com um disco. Um jogo de outra região que a do console pode não iniciar assim |

Configuração, capas, Neutrino, POPS e APPS ficam sempre no dispositivo de onde o NULD inicia.

### `[memorycard]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `modo` | `juego`, `compartida`, `fisica` | `juego` | `juego` = um memory card virtual por jogo (`VMC/<serial>.bin` no dispositivo do jogo, criado ao jogar pela primeira vez); `compartida` = um memory card virtual para todos (`VMC/NULD.bin`); `fisica` = o memory card do slot 1. Veja [Memory cards](Memory-Cards-pt) |

### `[video]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `modo` | `nativo`, `480p`, `1080i` | `480p` | Modo de vídeo dos jogos (forçado pelo seletor de modo GS do Neutrino; `nativo` mantém o do próprio jogo) |
| `pantalla` | `720p`, `480i` | `720p` | A saída do próprio menu. `480i` é para uma TV CRT (576i em consoles PAL); com ela, os jogos também passam a usar o nativo por padrão. L2+R2 alterna e salva aqui |

Não há 720p para os jogos: o GS só escala as linhas por números inteiros, então as ~448 linhas de um jogo sairiam
achatadas ou cortadas; 1080i é o que melhor preenche uma HDTV.

### `[sonido]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `volumen` | `0`-`100` | `100` | Volume dos sons do menu |

### `[red]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `ip` | `dhcp`, ou um IP fixo | `dhcp` | O endereço do PS2. UDPBD e udpfs sem catálogo precisam de um IP fixo |
| `mascara` | máscara de rede | `255.255.255.0` | Com um IP fixo |
| `puerta` | IP do gateway | vazio | Com um IP fixo |
| `dns` | IP do servidor DNS | vazio | Também vale com DHCP (ex. `1.1.1.1`). Se o roteador não fornecer nenhum, o NULD usa 1.1.1.1 |

### `[portadas]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `descargar` | `si`, `no` | `si` | Baixar as capas que faltam ao iniciar, com o cabo de rede conectado. Veja [Capas e arte](Covers-and-Art-pt) |

### `[actualizaciones]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `buscar` | `si`, `no` | `si` | Ao iniciar, com o cabo conectado, procurar uma versão mais nova do NULD (instalada com START). Veja [Atualizações](Updates-pt) |

### `[logros]`

| Chave | Valores | Padrão | O que faz |
|---|---|---|---|
| `activos` | `si`, `no` | `si` | RetroAchievements pelo cliente xeRAbora. `no` = nenhuma conquista |
| `servidor` | um IP, ou vazio | vazio | O IP do cliente; vazio = procurá-lo na rede. Veja [Conquistas](Achievements-pt) |

### `[jellyfin]`

Lida pelo aplicativo complementar [ORBIT Jellyfin](https://github.com/danielnuld/orbit-jellyfin) (instalado como
aplicativo em `APPS/`), não pelo próprio NULD.

| Chave | Padrão | O que faz |
|---|---|---|
| `servidor` | vazio | O servidor Jellyfin da casa (`http://IP:8096`); vazio = sem Jellyfin |
| `usuario`, `clave` | vazio | Usuário e senha |
| `subtitulos` | `spa` (`por` no modelo em português) | Idiomas das legendas de texto em ordem de preferência (`spa`, `eng`, `por`...), `no` = nenhuma. Durante o vídeo, quadrado troca a faixa |

### `[igr]`

De dentro de um jogo iniciado pelo Neutrino do NULD. Veja [Menu dentro do jogo](In-Game-Menu-pt).

| Chave | Padrão | O que faz |
|---|---|---|
| `menu` | `L1+L2+R1+R2+START+SELECT` | Abre o menu dentro do jogo sobre o jogo pausado |
| `reiniciar` | vazio (desativado) | Reinicia na hora, sem o menu |
| `apagar` | `L1+L2+R1+R2+L3+R3` | Desliga o console na hora |

Botões: `L1 L2 R1 R2 L3 R3 START SELECT ARRIBA ABAJO IZQUIERDA DERECHA TRIANGULO CIRCULO X CUADRADO` (os nomes em
inglês `UP DOWN LEFT RIGHT TRIANGLE CIRCLE CROSS SQUARE` também funcionam), unidos com `+`, em maiúsculas ou
minúsculas. Vazio = desativado. Um nome desconhecido desativa essa combinação em vez de adivinhar.

## Opções por jogo (triângulo)

Triângulo sobre um jogo de PS2 abre o painel de opções dele. Cima / baixo escolhem uma linha, esquerda / direita (ou
X) a mudam, triângulo ou círculo fecham e salvam. O cartão no canto superior direito mostra o save mais recente do
jogo e o seu ícone 3D.

| Linha | Valores | Salvo como |
|---|---|---|
| Vídeo | Padrão, Nativo, 480p, 1080i | `video = nativo \| 480p \| 1080i` |
| Compatibilidade de vídeo | Não, 1, 2, 3 (somado ao modo de vídeo forçado, então só vale com 480p ou 1080i) | `compat = 1-3` |
| Memory card | Padrão, Virtual do jogo, Virtual compartilhado, Físico (slot 1). Jogos do HD Loader: só o físico | `mc = juego \| compartida \| fisica` |
| Leitura rápida (0), Leitura síncrona (2), Sem hooks de syscalls (3), Emular DVD-DL (5), Corrigir buffer overrun (7) | Sim / Não cada uma | `gc = ` os modos `-gc` do Neutrino que estão ativos, ex. `gc = 23` |

As escolhas vão para `nuld/juegos.ini`: uma seção por serial (com hífen, ex. `[SLUS-20946]`) só com as chaves que
diferem do padrão. Exemplo:

```ini
[SLUS-21376]
video = 1080i
gc = 2
mc = fisica
```

## Outros arquivos que o NULD grava

| Arquivo | O que é |
|---|---|
| `nuld/estado.ini` | A última vista (`[ui] vista`) |
| `nuld/ra/<serial>.txt` | Hash do RetroAchievements de cada jogo, em cache |
| `nuld/red.elf` | O último aplicativo baixado do servidor da casa |
| `launcher.txt` (raiz da unidade) | O log: origens, rede, capas, inícios de jogos, atualizações |
