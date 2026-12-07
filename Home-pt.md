# NULD

[English](Home) · [Español](Home-es) · **Português**

NULD é um launcher de jogos que roda num PlayStation 2 de verdade. Ele lista seus jogos com as capas, inicia-os pelo
[Neutrino](https://github.com/rickgaiser/neutrino) e acrescenta o que um menu de console moderno tem: capas baixadas
pelo próprio console, ícones 3D dos saves, memory cards virtuais por jogo, um menu dentro do jogo, jogos servidos de
um servidor da casa e RetroAchievements no hardware real. A interface está em espanhol, inglês ou português.

Ele se chamava ORBIT até a v1.1. Atualizar mantém tudo (veja [Instalação](Installation-pt#vindo-do-orbit)).

- **Site, capturas de tela e vídeos:** https://danielnuld.github.io/nuld/
- **Manual do usuário:** https://danielnuld.github.io/nuld/manual.html
- **Download:** [versão mais recente](https://github.com/danielnuld/nuld/releases/latest)
- **Código-fonte:** https://github.com/danielnuld/nuld (GPL-3.0; o fork do Neutrino é AFL-3.0)

## Recursos

- **Três vistas** da sua biblioteca (carrossel, grade, lista) a 60 quadros por segundo, com filtros (Tudo, PS2, PS1,
  Apps) e uma tela de carregamento animada.
- **Capas baixadas pelo PS2** por HTTPS de [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers)
  (capas de PS1 de xlenore/psx-covers), decodificadas e com dithering no próprio console, e salvas na USB. As capas
  da pasta `ART/` do OPL também são lidas.
- **Ícones 3D dos saves**: o save mais recente de cada jogo, lido do memory card (ou do seu memory card virtual),
  girando na ficha de detalhes.
- **Todas as origens que o Neutrino conhece**: USB, HDD interno (exFAT ou HD Loader), MX4SIO, iLink, MMCE, UDPBD e um
  **servidor de jogos da casa** (udpfs + o serviço de catálogo do NULD), cujos jogos aparecem na hora e mantêm capas,
  conquistas e ícones dos saves.
- **Memory cards virtuais**, um por jogo (ou um compartilhado), criados ao jogar pela primeira vez, no próprio
  dispositivo do jogo.
- **Opções por jogo** (triângulo): modo de vídeo (nativo, 480p ou 1080i), modos de compatibilidade, memory card.
- **TVs CRT**: L2+R2 alterna o menu entre 720p e 480i (576i em consoles PAL), mesmo sem imagem.
- **Menu dentro do jogo**: segure L1+L2+R1+R2+START+SELECT num jogo para pausá-lo e reiniciar ou desligar; além de
  combinações diretas para reiniciar e desligar (In Game Reset).
- **RetroAchievements no console** pelo cliente [xeRAbora](https://github.com/hacan359/xerabora) na sua rede de
  casa, com um aviso de conquista desbloqueada dentro do jogo.
- **Discos, PS1 e aplicativos**: inicia o disco que está no leitor, jogos de PS1 pelo POPStarter e homebrew de
  `APPS/`.
- **Assistente de configuração** na primeira inicialização (START o abre de novo), que inclui instalar o
  inicializador do NULD num memory card e configurar o FreeMcBoot 1.966 para abri-lo.
- **Atualização automática**: com o cabo de rede conectado, o NULD encontra uma versão assinada mais nova e a instala
  com START.
- **Doze temas**, além de temas que qualquer pessoa pode fazer com uma pasta, um `theme.ini` e uma imagem.

## Guia do usuário

- [Instalação](Installation-pt): a USB, a primeira inicialização, a inicialização automática do FreeMcBoot, vindo do
  ORBIT
- [Configuração](Configuration-pt): cada chave do `config.ini`, as opções por jogo, os botões
- [Origens de jogos](Game-Sources-pt): USB, HDD, HD Loader, MMCE, MX4SIO, iLink, UDPBD, udpfs, discos, PS1,
  aplicativos
- [Servidor da casa](Home-Server-pt): udpfs + `nuld_catalog.py` no Linux
- [Capas e arte](Covers-and-Art-pt): downloads, `covers.py`, a pasta `ART/` do OPL
- [Memory cards](Memory-Cards-pt): memory cards por jogo, compartilhado e físico; o inicializador
- [Conquistas](Achievements-pt): RetroAchievements com o cliente xeRAbora
- [Temas](Themes-pt): os temas incluídos e como fazer o seu
- [Menu dentro do jogo](In-Game-Menu-pt): combinações, reiniciar e desligar
- [Atualizações](Updates-pt): como funciona a atualização automática
- [Solução de problemas](Troubleshooting-pt): problemas comuns e o log

## Desenvolvedores

- [Building](Building)
- [Architecture](Architecture)
- [Testing](Testing)
- [Release process](Release-Process)
- [Como contribuir](Contributing-pt)

## Requisitos

- Um PS2 que rode homebrew (FreeMcBoot ou similar). Testado num slim SCPH-75001.
- Uma USB (FAT32; exFAT para ISOs com mais de 4 GB), ou um MMCE (SD2PSX, MemCard PRO 2) no lugar dela.
- Rede (opcional): Ethernet integrada nos modelos slim, o adaptador de rede nos fat. Com cabo.
