# Instalação

[English](Installation) · [Español](Installation-es) · **Português**

## O que vem no zip da versão

O [zip da versão](https://github.com/danielnuld/nuld/releases/latest) (`NULD-vX.zip`, gerado por
[`tools/make_release.py`](https://github.com/danielnuld/nuld/blob/master/tools/make_release.py)) contém:

| Caminho | O que é |
|---|---|
| `launcher.elf` | O próprio NULD |
| `neutrino/` | O Neutrino (a build oficial de desenvolvimento) com `neutrino.elf`, `modules/ee_core.elf`, `modules/raagent.irx` e `modules/udpfs_fhi.irx` do NULD por cima |
| `DVD/`, `CD/` | pastas vazias para os seus ISOs |
| `server/` | o servidor de jogos da casa: `nuld_catalog.py`, `nuld_hash`, `udpfs_server.py`, unidades do systemd, `README.txt` (veja [Servidor da casa](Home-Server-pt)); vai para o servidor, não para a USB |
| `tools/covers.py` | transforma suas próprias imagens em capas (veja [Capas e arte](Covers-and-Art-pt)) |
| `QUICKSTART.txt`, `LICENSE` | |

## A USB

Copie `launcher.elf`, `neutrino/`, `DVD/` e `CD/` para a raiz de uma USB em FAT32 ou exFAT. O FAT32 não aceita
arquivos com mais de 4 GB: use exFAT para ISOs grandes.

```
raiz da USB
├── launcher.elf
├── neutrino/     o loader, com o menu dentro do jogo e o agente de conquistas do NULD
├── DVD/          ISOs de DVD de PS2
├── CD/           ISOs de CD de PS2
├── POPS/         jogos de PS1 (.VCD do POPStarter), opcional
├── APPS/         arquivos .ELF de homebrew, opcional
├── ART/          capas no estilo do OPL, opcional
├── covers/       gravada pelo NULD: as capas que ele baixa ou converte
├── VMC/          gravada pelo NULD: memory cards virtuais dos jogos desta unidade
├── nuld/         gravada pelo NULD: config.ini, juegos.ini, estado.ini, ra/, themes/
└── launcher.txt  gravado pelo NULD: o log
```

- **Jogos de PS2**: arquivos `.iso` em `DVD/` (jogos de CD em `CD/`). O NULD lê o serial de cada ISO no seu
  `SYSTEM.CNF`, ou num nome no estilo do OPL (`SLUS_209.46.God of War.iso`). Um ISO sem nenhum dos dois é ignorado.
- **Jogos de PS1**: arquivos `.VCD` do POPStarter em `POPS/`, junto com `POPSTARTER.ELF` e `POPS_IOX.PAK` (você
  precisa fornecê-los). Os jogos de PS1 só funcionam com o NULD numa USB.
- **Aplicativos**: um `.elf` solto em `APPS/`, ou uma pasta em `APPS/` com um `title.cfg` que tenha as linhas
  `title=` e `boot=` (a organização do OPL).

São listadas até 1024 entradas.

## Primeira inicialização

1. No PS2, abra `mass0:/launcher.elf` pelo uLaunchELF ou pelo FreeMcBoot.
2. O NULD grava `mass0:/nuld/config.ini` com todas as opções, comentadas, e o **assistente de configuração** abre
   sozinho. START o abre de novo a qualquer momento. Suas linhas:
   - **Idioma**: Español, English, Português.
   - **Tema**: aparece na hora atrás do painel.
   - **Jogos de**: caixas de seleção para USB, HDD, MX4SIO, ILINK, MMCE, UDPBD, UDPFS.
   - **Memory card**: virtual por jogo, virtual compartilhado ou físico.
   - **Vídeo**: nativo, 480p ou 1080i para os jogos.
   - **Rede**: DHCP, ou o IP fixo já escrito no `config.ini` (o assistente não consegue digitar um IP; para isso,
     edite `[red] ip`).
   - **Inicializador em**: o memory card (MC1 ou MC2) que recebe o `BOOT/NULD.ELF`.
   - **FreeMcBoot**: como o FreeMcBoot 1.966 abre o NULD (veja abaixo).
   - **Salvar**.
3. Esquerda / direita mudam uma linha, X marca ou desmarca uma origem, círculo ou START fecham sem salvar. Salvar
   aplica idioma, tema, memory card e vídeo na hora; o NULD só reinicia quando as origens de jogos ou a rede mudaram.
4. Escolha um jogo e aperte X.

O [vídeo de configuração](https://youtu.be/eqTNBGMIEXo) mostra o processo inteiro.

## Inicialização automática do FreeMcBoot e a volta de um jogo

O NULD instala um pequeno inicializador, `BOOT/NULD.ELF`, num memory card (um que já tenha uma pasta `BOOT/`, senão o
primeiro encontrado). O inicializador ativa a USB e abre `mass0:/launcher.elf`; sem a USB, ele avisa e continua
tentando. Veja [`boot/boot.c`](https://github.com/danielnuld/nuld/blob/master/boot/boot.c).

A linha **FreeMcBoot** do assistente edita `mc?:/SYS-CONF/FREEMCB.CNF` no memory card para que o FreeMcBoot 1.966
abra `mc?:/BOOT/NULD.ELF`:

- **Inicialização automática**,
- **um botão** (R1, L1, R2, L2, Triângulo, Círculo, Quadrado, X, Start ou Select), ou
- **um item no menu do FMCB** chamado NULD.

As outras opções do FMCB ficam como estavam, e o arquivo original é guardado como `FREEMCB.CNF.bak` (o primeiro
original é o que fica guardado). "Sem mudanças" deixa o arquivo como está.

Com o FMCB abrindo o inicializador automaticamente, **Reiniciar** no [menu dentro do jogo](In-Game-Menu-pt) reinicia
o console direto de volta no NULD.

## Rodando de um MMCE em vez de uma USB

Num SD2PSX ou MemCard PRO 2, copie os mesmos arquivos para o SD do cartão e abra `mmce0:/launcher.elf` (aponte a
inicialização automática do FMCB direto para ele). Configuração, capas, aplicativos e Neutrino ficam no cartão; uma
USB passa a ser uma origem de jogos extra e opcional. Os jogos de PS1 continuam precisando do NULD numa USB, e o MX4SIO
não pode ser usado junto. O inicializador sempre abre `mass0:/launcher.elf`, então, para a volta de um jogo, aponte o
FMCB para o próprio `mmce0:/launcher.elf`.

## Vindo do ORBIT

Não há nada para fazer à mão. Na primeira inicialização, o NULD:

- move `orbit/` para `nuld/` (config.ini, opções por jogo, dados de conquistas); se a unidade não conseguir movê-la,
  ela é usada onde está;
- instala `BOOT/NULD.ELF` e mantém `BOOT/ORBIT.ELF` atualizado onde ele existir, para que uma inicialização
  automática do FMCB que aponta para o nome antigo continue funcionando (o assistente pode apontá-la para o novo);
- continua usando `VMC/ORBIT.bin` como memory card virtual compartilhado onde você tiver um.

O ORBIT v1.1 pode se atualizar sozinho para o NULD ([Atualizações](Updates-pt)). De versões mais antigas, copie
`launcher.elf` **e** `neutrino/` por cima dos que estão na sua unidade.

## Atualizando à mão

Copie `launcher.elf` **e** `neutrino/` do zip por cima dos que estão na sua unidade. Sua pasta `nuld/`, as capas e os
memory cards virtuais ficam como estão.
