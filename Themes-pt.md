# Temas

[English](Themes) · [Español](Themes-es) · **Português**

Desde a v1.3 o NULD tem doze temas incluídos, e qualquer outro tema é uma pasta que você coloca na unidade. Cada tema
tem suas próprias cores, fundo animado, tela de carregamento, tela de início do jogo e jeito de marcar o jogo
selecionado. A disposição da tela é a mesma em todos.

## Escolhendo um tema

Aperte START, vá até **Tema** e mova para a esquerda / direita: cada tema aparece na hora atrás do painel. **Salvar**
o guarda como `[ui] tema` no `config.ini`. Você também pode escrever a chave à mão.

| Tema | `tema =` | Observações |
|---|---|---|
| Torres | `torres` | O padrão: prismas de luz numa noite azul |
| NULD | `nuld` | Preto e verde ácido, o visual da v1.2 |
| Cristal | `cristal` | |
| Aurora | `aurora` | |
| Liquid | `liquid` | Título cromado |
| Onda | `onda` | |
| Orbit | `orbit` | Título cromado |
| Techstep | `techstep` | |
| Wireframe | `wireframe` | Fantasma magenta no título |
| Neuro | `neuro` | |
| Fósforo | `fosforo` | Scanlines, capas desfocadas numa só cor |
| Papel | `papel` | |

Só Torres e NULD tiveram o tempo medido num console (60 quadros por segundo num SCPH-75001); os outros dez rodaram no
mesmo console sem travadas visíveis, mas não foram medidos.

## Fazendo um tema

O guia completo é o [`docs/themes.pt-BR.md`](https://github.com/danielnuld/nuld/blob/master/docs/themes.pt-BR.md),
com um exemplo pronto em [`docs/themes/ocaso`](https://github.com/danielnuld/nuld/tree/master/docs/themes/ocaso). O
[criador de temas](https://danielnuld.github.io/nuld/themes.html) monta a pasta no navegador, com uma prévia ao vivo
da tela inicial, e a baixa como um zip.

```
nuld/themes/
└── ocaso/              o nome da pasta é o que o config.ini guarda ([ui] tema = ocaso)
    ├── theme.ini       nome, base e cores
    └── fondo.jpg       opcional: a imagem de fundo (ou fondo.png)
```

- A pasta vai em `nuld/themes/` no dispositivo de onde o NULD inicia (a USB, ou o cartão do MMCE).
- São lidas até **8** pastas. Uma pasta com o nome de um tema incluído é ignorada. Nomes de pasta: no máximo 31
  caracteres; letras e números simples são a escolha segura.
- Os seus temas vêm depois dos incluídos no seletor.

### theme.ini

```ini
nombre = Ocaso        ; o nome mostrado no painel de configuração (o nome da pasta se faltar)
base = nuld           ; o tema incluído de onde este parte (nuld se faltar)

[colores]             ; RRGGBB, sem "#". Toda cor que você omitir fica a da base
fondo = 0E0714
panel = 1A0F22
fila = 3A2140
borde = 6A4A66
tenue = 5A4458
texto = FFF4E8
texto2 = E8D2C4
etiqueta = C9A9A0
acento = FF8A3C
acero = 2A1830
inverso = 0E0714
```

`base` dá ao seu tema tudo o que não é cor: as telas de carregamento e de início do jogo (e o som do carregamento), o
que é desenhado em volta da capa selecionada, o fundo animado (a menos que você dê uma imagem) e o jeito de desenhar o
título. As luzes próprias da base mantêm as cores delas, então escolha uma base que combine com as suas. `nuld` é a
mais neutra: os cantos dela seguem o seu `acento`.

| Chave | Usada para |
|---|---|
| `fondo` | o fundo onde nada mais é desenhado; o que aparece se a imagem não puder ser lida |
| `panel` | painéis: configuração, opções, a ficha de detalhes, o painel atrás da lista |
| `fila` | a linha selecionada; a moldura das opções desativadas |
| `borde` | bordas de 1 px de painéis, capas e chips; linhas divisórias |
| `tenue` | o que está desativado: opções desmarcadas, troféus não conquistados |
| `texto` | títulos e texto principal |
| `texto2` | texto secundário |
| `etiqueta` | rótulos pequenos na fonte mono (seriais, contadores, a linha de estado) |
| `acento` | a seleção. `acento = portada` segue a cor da capa selecionada |
| `acero` | preenchimentos discretos: opções ativadas, a parte vazia das barras |
| `inverso` | texto desenhado sobre um preenchimento `acento` ou `texto` |

### A imagem de fundo

- `fondo.jpg` ou `fondo.png` (o JPG vence se os dois estiverem lá), **1280 x 720**, com menos de 4 MB. JPEG baseline
  ou progressivo, RGB; a transparência do PNG sai quase preta.
- O console a converte uma vez para cor de 15 bits com dithering (alguns segundos de tela preta ao iniciar). Grão de
  filme vira pontos: mantenha a imagem limpa.
- Ela substitui o fundo animado da base. Deixe-a calma onde fica o texto: canto superior esquerdo, metade esquerda,
  parte de baixo.
- Uma imagem de tela cheia custa ao console cerca de 3 ms por quadro.

### O que um tema não pode mudar

Posições e tamanhos, fontes, ícones, sons, novas animações, e as cores próprias das telas de carregamento e de início
do jogo.

### Se ele não aparecer

- A pasta precisa estar em `nuld/themes/<name>/theme.ini` no mesmo dispositivo que `nuld/config.ini`.
- Uma cor que não tenha exatamente seis dígitos hexadecimais é ignorada.
- Uma cor lisa no lugar da sua imagem quer dizer que ela não pôde ser decodificada (JPEG CMYK, mais de 4 MB) ou que a
  memória acabou: salve-a de novo como um JPEG RGB simples, 1280 x 720.
- Se o tema do `config.ini` não existir mais, o NULD inicia com Torres.

Para compartilhar um tema, compacte a pasta num zip; diga em que versão do NULD você o fez, e só inclua arte que você
tenha direito de compartilhar.
