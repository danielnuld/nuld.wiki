# Solução de problemas

[English](Troubleshooting) · [Español](Troubleshooting-es) · **Português**

Primeiros passos:

- **SELECT** na tela inicial mostra cada origem de jogos (jogos encontrados, ou por que falhou) e a rede.
- **`launcher.txt`**, na raiz da unidade de onde o NULD inicia, registra cada inicialização: as origens, a rede, as
  capas, as conquistas, a busca por atualizações e os argumentos exatos de cada início de jogo.

## Tela

**Tela preta numa TV CRT.** O menu é 720p, que uma CRT mostra como tela preta. Aperte **L2+R2** juntos (funciona sem
imagem) para mudar o menu para 480i (576i em consoles PAL); isso fica salvo como `[video] pantalla`. Em 480i, os
jogos também passam a usar o modo de vídeo nativo por padrão.

**Tela preta com um jogo.** Tente 480p em vez de nativo com triângulo, ou um modo de compatibilidade. O modo de vídeo
"Nativo" pode dar tela preta em algumas configurações de HDTV: nesse caso, mantenha o padrão 480p.

**Tela preta depois da tela de carregamento, em toda inicialização (v1.2.8).** Defina
`[actualizaciones] buscar = no` em `nuld/config.ini`, inicie, atualize à mão e depois volte a opção. Corrigido na
v1.2.11.

**Um jogo não inicia com o logo do PlayStation 2 ativado.** Um jogo de outra região que a do console (PAL num NTSC ou
o contrário) pode não iniciar com `[juegos] logo = si`: volte para `no`.

## Jogos

**Uma origem não mostra jogos.** SELECT lista cada origem e por que ela falhou. Motivos comuns:

- Os ISOs não estão em `DVD/` ou `CD/` na raiz do dispositivo.
- Um ISO sem serial no `SYSTEM.CNF` e sem nome no estilo do OPL (`SLUS_209.46.Title.iso`) é ignorado.
- Um arquivo com mais de 4 GB em FAT32: formate a unidade como exFAT.
- `mx4sio` e `mmce` juntos: só o MX4SIO é usado. O MX4SIO não funciona com o NULD rodando de um MMCE.
- UDPBD, ou udpfs sem catálogo: precisam de um IP fixo em `[red] ip` ("UDPBD / UDPFS sem catálogo precisam de um IP
  fixo"). "O servidor UDPFS não respondeu (o PS2 é <ip>, mesma rede?)" quer dizer que o servidor não foi encontrado.
- Uma palavra desconhecida em `[juegos] origen`: o NULD volta para a USB e avisa.

**"Falta o Neutrino: copie-o para a pasta neutrino/".** `neutrino/neutrino.elf` não está na unidade de onde o NULD
inicia. Copie a pasta `neutrino/` do zip.

**"Nome do ISO longo demais para o Neutrino: encurte-o".** O Neutrino aceita cerca de 255 bytes de argumentos no
total; renomeie o ISO.

**"Faltam POPSTARTER.ELF e POPS_IOX.PAK em mass0:/POPS/".** Os jogos de PS1 precisam dos dois arquivos em `POPS/` na
USB.

**"Não foi possível criar o memory card virtual".** O dispositivo do jogo não tem espaço para um memory card de 8 MB
ou não pode ser gravado.

**Jogos do servidor da casa travam ou falham.** Use cabo nas duas pontas; o udpfs não aguenta a perda de pacotes do
WiFi. Confira `curl http://<server>:18290/catalog` e o firewall (UDP 62966, TCP 18290). Veja
[Servidor da casa](Home-Server-pt).

## Capas

**Sem capas.** Confira o cabo e `[portadas] descargar = si`. A linha depois da tela de carregamento e o
`launcher.txt` dizem qual etapa falhou.

- **"Sem DNS"**: defina `[red] dns = 1.1.1.1`.
- Com o UDPBD em uso, a rede do launcher não fica disponível ("o adaptador é do UDPBD"), então nada é baixado.
- Um jogo cuja capa não está na coleção do xlenore fica com o cartão desenhado; faça uma com o `covers.py`
  ([Capas e arte](Covers-and-Art-pt)).

## Conquistas

- **"Conquistas: sem servidor"**: o cliente xeRAbora não respondeu. Confira se ele está rodando na mesma rede e
  defina o IP dele em `[logros] servidor`.
- **"Conquistas: sem rede"**: sem cabo, ou sem endereço.
- Use o xeRAbora **v0.1.0-alpha.9**, a versão com que o NULD é testado.
- Jogos do HD Loader, discos, jogos de PS1 e aplicativos não têm conquistas.

Veja [Conquistas](Achievements-pt).

## Menu dentro do jogo

- O menu e as combinações precisam do `neutrino/` do NULD (atualize-o junto com `launcher.elf`).
- **Reiniciar não volta ao NULD**: o FreeMcBoot precisa abrir automaticamente `mc?:/BOOT/NULD.ELF`; defina isso na
  linha FreeMcBoot do assistente de configuração. Com o NULD rodando de um MMCE: aponte a inicialização automática do
  FMCB para `mmce0:/launcher.elf`.
- Um adaptador 8BitDo com um DualSense não conseguia escolher uma opção no menu (notas da v1.2.4); o menu fecha
  sozinho depois de 10 segundos sem entrada. Um controle com fio funciona.

## Configurações

**Uma opção não tem efeito.** Algumas só são lidas ao iniciar: as origens de jogos e a rede. O assistente de
configuração reinicia o NULD quando você muda essas. As edições feitas à mão no `config.ini` valem a partir da próxima
inicialização.

**Relatando um problema.** Abra uma [issue](https://github.com/danielnuld/nuld/issues) com a sua versão do NULD, o
modelo do console, a origem do jogo e as linhas relevantes do `launcher.txt`.
