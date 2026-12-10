# Configuração web

[English](Web-Config) · [Español](Web-Config-es) · **Português**

Mude os ajustes do NULD e as opções dos seus jogos pelo celular ou por um PC, sem digitar com o controle. O PS2
serve uma pequena página web enquanto você precisa dela.

## Como abrir

1. Conecte o cabo de rede. O console precisa de um endereço IP (por DHCP ou o fixo de `[red]`).
2. Aperte **START** para abrir o painel de configuração e vá até a aba **CELULAR** com **L1 / R1**. A aba só aparece
   quando há rede.
3. Escaneie o código QR, ou digite o endereço mostrado (`http://<ip>/<código>`) num navegador de um celular ou PC da
   mesma rede.

A página funciona enquanto a aba CELULAR está aberta. Fechar a aba ou o painel, ou iniciar um jogo, desliga o
servidor.

## O que dá para mudar

- **Ajustes**: todas as chaves do [`config.ini`](Configuration-pt), agrupadas como as abas do painel:
  - chaves para sim / não;
  - listas para escolher um valor;
  - botões para as origens de jogos e os botões do menu dentro do jogo;
  - um controle deslizante para o volume;
  - campos de texto para endereços e servidores.

  A senha do Jellyfin nunca é enviada ao navegador: deixe vazia para mantê-la, ou digite outra para mudá-la.
- **Jogos**: busque por título ou serial, filtre por todos, favoritos, PS2, PS1 ou apps, e toque na estrela para
  marcar um favorito. Toque num jogo de PS2 para escolher o modo de vídeo, memory card, modo de compatibilidade e
  modos do Neutrino: o mesmo que o painel △ na TV.

Cada mudança aparece na TV na hora e é salva na USB em menos de um segundo: `config.ini` para os ajustes e
`juegos.ini` para os jogos. Os ajustes lidos só ao iniciar, como as origens de jogos e a rede, avisam na página.
Valem na próxima vez que o NULD iniciar.

## Segurança

- O endereço leva um código de 4 letras, novo a cada vez que a aba abre. Qualquer outro endereço do console responde
  "não encontrado", então outros aparelhos da sua rede não mudam nada sem o código da sua TV.
- Só funciona na sua rede local, e só enquanto a aba está aberta.
- Os endereços são conferidos antes de serem salvos (`dhcp` ou um IP válido), então um erro de digitação não deixa o
  console sem rede.

## Problemas comuns

- **A aba CELULAR não aparece**: o console está sem rede. Confira o cabo, e o IP na tela de status (SELECT).
- **"Sem resposta do console" na página**: a aba CELULAR foi fechada. Abra de novo: o código muda, então escaneie o
  QR novo.
- **A página não carrega**: o celular precisa estar na mesma rede que o PS2 (não nos dados móveis nem numa Wi-Fi de
  visitantes).
