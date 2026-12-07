# Memory cards

[English](Memory-Cards) · [Español](Memory-Cards-es) · **Português**

Os jogos de PS2 iniciados pelo Neutrino podem salvar num **memory card virtual** (um arquivo de imagem de memory card
de 8 MB) ou no **memory card físico** do slot 1. Escolha o padrão em `[memorycard] modo`, no assistente de
configuração, ou por jogo com triângulo.

| Modo | Valor no `config.ini` | Para onde vão os saves |
|---|---|---|
| Virtual por jogo (padrão) | `juego` | `VMC/<serial>.bin` no próprio dispositivo do jogo, ex. `VMC/SLUS-21376.bin` |
| Virtual compartilhado | `compartida` | `VMC/NULD.bin` no dispositivo do jogo, um memory card para todos os jogos |
| Físico | `fisica` | o memory card do slot 1 |

- Um memory card virtual é criado na primeira vez que você joga o jogo ("Criando memory card virtual (8 MB)", alguns
  segundos).
- O Neutrino o entrega como o memory card do **slot 1**.
- O formato é o que o `mc_emu` do Neutrino entrega (8 MB, sem ECC); o código é
  [`src/vmc.c`](https://github.com/danielnuld/nuld/blob/master/src/vmc.c).
- Memory cards vindos do ORBIT: onde `VMC/ORBIT.bin` existir, ele continua sendo usado como o memory card
  compartilhado.

## Casos especiais

- **Jogos do HD Loader** só podem usar o memory card físico (as partições do HD Loader são somente leitura).
- **Jogos num MMCE** (SD2PSX, MemCard PRO 2) não recebem um memory card virtual do NULD: o MMCE muda para o seu
  próprio memory card desse jogo.
- **Qualquer MMCE no console** recebe o ID do jogo a cada início, seja qual for a origem do jogo, e muda para o memory
  card desse jogo. Se você quer que os saves vão para lá em vez do memory card virtual da USB, defina o memory card do
  jogo como `fisica` (triângulo), ou `[memorycard] modo = fisica` para todos os jogos.
- **Jogos no servidor da casa** guardam os memory cards virtuais no servidor, em `<root>/VMC/`; o catálogo os cria.
  Veja [Servidor da casa](Home-Server-pt).

## Ícones dos saves

A ficha de detalhes mostra o save mais recente do jogo e o seu ícone 3D, lido do memory card que o jogo usa: o
virtual, ou o físico do slot 1 quando escolhido. Quando você muda o memory card de um jogo com triângulo, o ícone é
lido de novo do novo memory card.

## O inicializador: BOOT/NULD.ELF

O NULD grava um pequeno programa, `BOOT/NULD.ELF`, num memory card: um que já tenha uma pasta `BOOT/` (OSDMenu,
FreeMcBoot), senão o primeiro encontrado. Um aviso informa quando ele foi gravado. A linha **Inicializador em** do
assistente de configuração escolhe o memory card (MC1 ou MC2).

O inicializador é necessário porque, depois do Reiniciar dentro do jogo, só sobra a ROM, então a volta precisa
começar num memory card. Ele ativa a USB e abre `mass0:/launcher.elf`; sem USB, ele pede uma e tenta de novo sozinho.
Ele também pode ser a inicialização automática do FreeMcBoot ou do OSDMenu. Código-fonte:
[`boot/boot.c`](https://github.com/danielnuld/nuld/blob/master/boot/boot.c).

- O launcher em si só é atualizado na USB; o inicializador apenas o abre.
- `BOOT/ORBIT.ELF` (o nome do ORBIT até a v1.1) é mantido atualizado onde existir, nunca criado.
- O inicializador é instalado quando há uma combinação de menu dentro do jogo ou de reinício definida (`[igr] menu`
  vem ativado por padrão).
- Sem memory card, não há como voltar de um jogo; o launcher continua funcionando.

Veja [Instalação](Installation-pt#inicialização-automática-do-freemcboot-e-a-volta-de-um-jogo) para configurar o
FreeMcBoot para abri-lo.
