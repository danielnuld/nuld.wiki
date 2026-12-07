# Menu dentro do jogo e IGR

[English](In-Game-Menu) · [Español](In-Game-Menu-es) · **Português**

O NULD inclui um fork do Neutrino (`third_party/neutrino-igr`, AFL-3.0) que acrescenta um menu dentro do jogo e o In
Game Reset (IGR) aos jogos que ele inicia. A técnica de IGR foi portada do Open PS2 Loader.

## As combinações

Definidas em `config.ini` `[igr]` (veja [Configuração](Configuration-pt#igr)):

| Chave | Padrão | O que faz |
|---|---|---|
| `menu` | `L1+L2+R1+R2+START+SELECT` | Pausa o jogo e abre o menu |
| `reiniciar` | vazio (desativado) | Reinicia o console na hora |
| `apagar` | `L1+L2+R1+R2+L3+R3` | Desliga o console na hora |

Segure todos os botões de uma combinação juntos.

## O menu

O menu desenha uma caixa sobre o jogo pausado com três itens: **Reiniciar**, **Desligar**, **Cancelar** (no idioma de
`[ui] idioma`).

- Cima / baixo movem; X escolhe; círculo ou START cancelam. O cursor começa em Cancelar.
- Sem nenhum botão novo apertado por 10 segundos, o menu fecha sozinho e o jogo continua (um controle cuja entrada não
  é lida já não pode deixar um jogo congelado).
- O menu espera um momento quando o jogo não está desenhando (até 2 segundos) antes de aparecer.

## Reiniciar: de volta ao NULD

Reiniciar reinicia o console como ao ligá-lo. Para voltar ao NULD, o FreeMcBoot precisa abrir automaticamente
`mc?:/BOOT/NULD.ELF`, o [inicializador](Memory-Cards-pt#o-inicializador-bootnuldelf) que o NULD instala. O assistente
de configuração deixa isso pronto
([Instalação](Installation-pt#inicialização-automática-do-freemcboot-e-a-volta-de-um-jogo)).

## Requisitos e limites

- O menu e as combinações só funcionam em jogos iniciados pelo NULD com o seu próprio `neutrino/neutrino.elf`. O NULD
  verifica esse arquivo ao iniciar; com a build oficial do Neutrino, os jogos iniciam sem eles.
- Atualize `neutrino/` junto com `launcher.elf` (o menu fica em `neutrino/modules/ee_core.elf`).
- As notas da versão informam que um adaptador 8BitDo com um DualSense ainda não conseguia escolher uma opção no menu
  (v1.2.4); um controle com fio funciona.

## No código-fonte

| Arquivo | O que é |
|---|---|
| [`third_party/neutrino-igr/igr.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/igr.c) | O hook do controle e as combinações, portados do `padhook.c` do OPL |
| [`third_party/neutrino-igr/menu.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/menu.c) | O menu e o aviso de conquista desbloqueada |
| [`third_party/neutrino-igr/patch_neutrino.py`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/patch_neutrino.py) | Alterações aplicadas a um checkout do Neutrino |
| [`tools/build_neutrino.sh`](https://github.com/danielnuld/nuld/blob/master/tools/build_neutrino.sh) | Compila o fork (veja [Building](Building)) |

O fork acrescenta estas opções ao `neutrino.elf`, passadas pelo launcher: `-igr=<mask>` (combinação de reinício),
`-igrmenu=<mask>`, `-igroff=<mask>`, `-igrexit=rom0:OSDSYS` (o que o Reiniciar executa), `-igrlang=en|pt`, e
`-cfg=ra` com a lista de observação das conquistas.
