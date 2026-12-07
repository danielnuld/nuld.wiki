# Como contribuir

[English](Contributing) · [Español](Contributing-es) · **Português**

Contribuições são bem-vindas: relatos de bugs, correções, temas, traduções e recursos.

- Leia o [`CONTRIBUTING.pt-BR.md`](https://github.com/danielnuld/nuld/blob/master/CONTRIBUTING.pt-BR.md) e o
  [Código de Conduta](https://github.com/danielnuld/nuld/blob/master/CODE_OF_CONDUCT.pt-BR.md).
- Relate bugs no [rastreador de issues](https://github.com/danielnuld/nuld/issues) com a sua versão do NULD, o modelo
  do console, a origem do jogo e as linhas relevantes do `launcher.txt`.

## Pull requests

- Abra os pull requests contra `master`.
- Eles são integrados com **squash**, então o título do PR vira a mensagem do commit: faça-o dizer o que mudou.
- Todas as conversas de revisão precisam estar resolvidas antes da integração.
- A CI precisa passar: `make test` no host e a build do `launcher.elf` no contêiner do ps2dev
  ([`.github/workflows/build.yml`](https://github.com/danielnuld/nuld/blob/master/.github/workflows/build.yml)).
  PRs que mexem no caminho de lançamento de versões também rodam um ensaio de empacotamento sem assinatura.

## Antes de abrir um

- Compile e rode `make test` ([Building](Building), [Testing](Testing)).
- Teste num PS2 de verdade quando a mudança mexer no que o console faz. O PCSX2 não é a referência; diga no PR em que
  você testou e como.
- Todo texto novo na tela é escrito como `L("español", "English")` onde é usado, e precisa da sua entrada em português
  em `src/lang_pt.c` (o `tools/lang_check.py`, parte do `make test`, verifica isso).
- Chaves novas do `config.ini` vão no modelo em `src/config.c`, nos três idiomas, com um comentário.
- Fatos sobre hardware, o SDK ou protocolos vão em
  [`docs/sources.md`](https://github.com/danielnuld/nuld/blob/master/docs/sources.md) com a sua fonte.

## Temas

Um tema não precisa de código: veja [Temas](Themes-pt) e
[`docs/themes.pt-BR.md`](https://github.com/danielnuld/nuld/blob/master/docs/themes.pt-BR.md).

## Licença

O NULD é GPL-3.0 (o launcher liga estaticamente o wolfSSL, GPL-3.0+). O fork do Neutrino em
`third_party/neutrino-igr` é AFL-3.0, como o Neutrino.
