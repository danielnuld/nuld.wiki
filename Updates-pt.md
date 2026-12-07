# Atualizações

[English](Updates) · [Español](Updates-es) · **Português**

Desde a v1.1 o NULD se atualiza sozinho pela rede.

## Para usuários

- Com `[actualizaciones] buscar = si` (o padrão) e o cabo de rede conectado, o NULD procura uma versão mais nova ao
  iniciar. Um aviso diz "NULD vX disponível: START para atualizar".
- START abre o assistente de configuração com **Atualizar NULD para vX** como primeira linha. X a instala e mostra o
  que foi feito em cada arquivo; X de novo inicia o novo NULD.
- Cada arquivo é baixado e verificado contra um manifesto assinado com a chave das versões **antes** de qualquer coisa
  ser substituída. Só os arquivos diferentes são baixados. A troca é tudo ou nada, e os arquivos antigos são guardados
  como `<file>.old`.
- Para desativar: `[actualizaciones] buscar = no`.
- O que aconteceu fica registrado em `launcher.txt` (`nuld update: ...`).

A atualização cobre os arquivos próprios do NULD: `launcher.elf`, `neutrino/neutrino.elf`,
`neutrino/modules/ee_core.elf`, `neutrino/modules/raagent.irx` e `neutrino/modules/udpfs_fhi.irx`. Os arquivos do
servidor da casa (`nuld_catalog.py`, `nuld_hash`) são atualizados à mão
([Servidor da casa](Home-Server-pt#atualizando-o-servidor)).

Para atualizar à mão, copie `launcher.elf` **e** `neutrino/` do zip da versão por cima dos que estão na sua unidade.

## Como funciona

1. O launcher busca `update.txt` e `update.sig` em
   `https://github.com/danielnuld/nuld/releases/latest/download/`, ou seja, na versão **publicada** mais recente.
2. `update.sig` é uma assinatura ECDSA P-256 (DER, sobre SHA-256) do `update.txt`. O launcher a verifica com a chave
   pública embutida nele ([`src/update_sig.c`](https://github.com/danielnuld/nuld/blob/master/src/update_sig.c),
   a mesma chave de [`tools/update-key.pub.pem`](https://github.com/danielnuld/nuld/blob/master/tools/update-key.pub.pem)).
   Um manifesto sem assinatura ou mal assinado é ignorado.
3. Se a versão do manifesto for mais nova que a `NULD_VERSION` em execução, o aviso aparece.
4. Na instalação, cada arquivo listado é baixado, verificado quanto ao tamanho e ao SHA-256 e gravado como
   `<file>.new`; só quando todos os arquivos chegaram, os antigos são renomeados para `.old` e os novos vão para o
   lugar deles.

O `update.txt` é assim:

```
version = v1.3
file = launcher.elf launcher.elf <size> <sha256>
file = ee_core.elf neutrino/modules/ee_core.elf <size> <sha256>
...
```

Ele é gravado e assinado por [`tools/make_update.py`](https://github.com/danielnuld/nuld/blob/master/tools/make_update.py);
os arquivos são assets soltos da versão no GitHub, ao lado do zip.

**Publicar uma versão chega a todos os consoles** que procuram atualizações. Por isso a CI só deixa um rascunho, e uma
pessoa o publica. Veja [Release process](Release-Process).

Código: [`src/selfupd.c`](https://github.com/danielnuld/nuld/blob/master/src/selfupd.c) (verificação e instalação),
[`src/update.c`](https://github.com/danielnuld/nuld/blob/master/src/update.c) (leitura do manifesto).

## Tela preta depois da tela de carregamento (v1.2.8)

A v1.2.8 podia travar ao iniciar quando o GitHub parava de responder durante a busca por atualizações. Corrigido na
v1.2.11 (as leituras HTTPS desistem depois de 8 segundos de silêncio). Se você estiver preso na v1.2.8: defina
`[actualizaciones] buscar = no` em `nuld/config.ini` na USB, inicie, atualize à mão e depois volte a opção.
