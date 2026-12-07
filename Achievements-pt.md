# Conquistas

[English](Achievements) · [Español](Achievements-es) · **Português**

O NULD leva o [RetroAchievements](https://retroachievements.org/) a um PS2 de verdade com a ajuda do cliente
[xeRAbora](https://github.com/hacan359/xerabora), que roda num PC ou servidor da sua rede de casa e fica conectado à
sua conta do RetroAchievements.

## Configuração

1. Num PC ou servidor da mesma rede, rode o cliente xeRAbora **v0.1.0-alpha.9** e entre na sua conta. Essa é a
   versão com que o NULD é testado: o xeRAbora está em desenvolvimento ativo e versões mais novas podem mudar o
   protocolo. Download: https://github.com/hacan359/xerabora/releases/tag/v0.1.0-alpha.9
2. No PS2, mantenha `[logros] activos = si` (o padrão) e conecte o cabo de rede.
3. Deixe `[logros] servidor` vazio para procurar o cliente na rede, ou defina o IP dele.

## Como funciona

- **Identificar**: quando você seleciona um jogo de PS2, o NULD calcula o hash compatível com o rcheevos (MD5 do nome
  e dos bytes do executável de boot, como o `rc_hash_ps2` do rcheevos) e o guarda em cache em
  `nuld/ra/<serial>.txt`. Os jogos do [servidor da casa](Home-Server-pt) recebem o hash do catálogo.
- **Perguntar**: o NULD pergunta ao cliente (UDP 18194) se o jogo tem um conjunto. Os jogos que têm mostram a
  etiqueta de conquistas e quantas conquistas ele tem.
- **Listar**: círculo abre a lista completa com os pontos e o seu progresso, lida da página do cliente (porta 18280).
  Cima / baixo movem, esquerda / direita mudam de página, círculo ou triângulo fecham.
- **Jogar**: aperte X a qualquer momento; o NULD não espera pela resposta. A tela de início do jogo diz "Com
  conquistas", ou "Sem conquistas: ainda sem resposta".
- **Dentro do jogo**: o launcher passa ao Neutrino a lista de observação do jogo, vinda do cliente, e o fork do
  Neutrino do NULD carrega um agente, `raagent.irx`, na pilha de rede do Neutrino. A cada quadro, a memória observada
  do jogo é copiada para o agente, que a transmite ao cliente; o cliente desbloqueia as conquistas no seu perfil.
- **Aviso de desbloqueio**: quando o cliente anuncia um desbloqueio, o jogo pausa por cerca de 2,5 segundos sob uma
  caixa com "CONQUISTA DESBLOQUEADA 5 PTS" (ou o texto em espanhol / inglês) e o título da conquista. Os títulos vêm
  da lista do cliente no momento do início (as que faltam conquistar, até 128 por jogo).

Avisos na tela inicial: "Conquistas: sem rede" (sem cabo ou sem endereço), "Conquistas: sem servidor" (o cliente não
respondeu: defina o IP dele em `[logros] servidor`).

## O que não tem conquistas

- Jogos do HD Loader e o disco no leitor (não há arquivo ISO para calcular o hash).
- Jogos de PS1 e aplicativos.
- Jogos iniciados com a build oficial do Neutrino em vez do fork do NULD (o NULD verifica `neutrino/neutrino.elf`).

## Código

- [`src/achievements.c`](https://github.com/danielnuld/nuld/blob/master/src/achievements.c),
  [`src/achievements_io.c`](https://github.com/danielnuld/nuld/blob/master/src/achievements_io.c): hash, protocolo
  do cliente, lista de observação.
- [`src/ra.c`](https://github.com/danielnuld/nuld/blob/master/src/ra.c): a ligação com o launcher (worker, cache,
  lista).
- [`third_party/neutrino-igr/raagent`](https://github.com/danielnuld/nuld/tree/master/third_party/neutrino-igr/raagent):
  o agente do IOP; [`third_party/neutrino-igr/ra.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/ra.c):
  o lado da captura dentro do jogo.
