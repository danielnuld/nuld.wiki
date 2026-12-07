# Origens de jogos

[English](Game-Sources) · [Español](Game-Sources-es) · **Português**

O NULD procura ISOs de PS2 nas pastas `DVD/` e `CD/` de cada origem listada em `[juegos] origen` (separadas por
vírgulas), ou marcada na linha **Jogos de** do assistente de configuração. Configuração, capas, Neutrino, POPS e APPS
ficam sempre no dispositivo de onde o NULD inicia.

```ini
[juegos]
origen = usb, hdd, udpfs
```

SELECT mostra o estado de cada origem: quantos jogos ela encontrou, ou por que falhou. A primeira origem que não
funcionou também aparece num aviso depois da tela de carregamento.

Os drivers e pontos de montagem estão em [`src/sources.c`](https://github.com/danielnuld/nuld/blob/master/src/sources.c).

| Chave | Origem | Observações |
|---|---|---|
| `usb` | USB (`mass0:`) | FAT32 ou exFAT. O padrão |
| `hdd` | Disco rígido interno | Um disco exFAT/FAT, ou um disco APA com partições do HD Loader |
| `mx4sio` | MX4SIO (cartão SD na porta do memory card) | Não junto com `mmce` |
| `ilink` | Disco iLink (FireWire) | |
| `mmce` | MMCE: SD2PSX, MemCard PRO 2 (`mmce0:` e `mmce1:`) | Não junto com `mx4sio` |
| `udpbd` | Dispositivo de blocos UDPBD pela rede | Precisa de um IP fixo em `[red] ip` |
| `udpfs` | udpfs pela rede | Com `[juegos] servidor`: o catálogo do NULD. Sem: qualquer servidor udpfs, é preciso IP fixo |

## USB

A unidade de onde o NULD inicia. Quando o NULD roda de um MMCE, `usb` faz de uma USB uma origem de jogos extra.

## HDD interno

`hdd` carrega o driver ATA e monta o disco como `ata0:` quando ele tem uma partição FAT/exFAT, com as pastas `DVD/` e
`CD/` como na USB. Se não houver nenhuma, o NULD verifica se há um disco APA e lista as partições do **HD Loader** dele
(partições principais do tipo `0x1337`). Os jogos do HD Loader:

- são iniciados sem o quick boot do Neutrino (`-bsd=ata -bsdfs=hdl`);
- só podem usar o memory card físico (o HD Loader é somente leitura);
- não têm conquistas (não há arquivo ISO para calcular o hash).

## MX4SIO e MMCE

Os dois ficam no SIO2 do slot 2, então não funcionam juntos: com os dois em `origen`, o NULD usa o MX4SIO. Com o
próprio NULD rodando de um MMCE, o MX4SIO não fica disponível.

Qualquer MMCE (MemCard PRO 2, SD2PSX) recebe o ID do jogo a cada início, seja qual for a origem do jogo, e muda para
o memory card próprio desse jogo. Um jogo guardado no MMCE usa o memory card por jogo do próprio MMCE em vez de um
memory card virtual do NULD. Para salvar no MMCE em vez de no memory card virtual da USB, defina o memory card do
jogo como `fisica` (triângulo, ou `[memorycard] modo = fisica` para todos os jogos). Veja
[Memory cards](Memory-Cards-pt).

## iLink

Carrega `iLinkman` e `IEEE1394_bd_mini` e monta o disco como `ilink0:`.

## UDPBD

Usa os módulos `smap`, `ministack` e `udpbd` do Neutrino, de `neutrino/modules`. A pilha de rede do Neutrino não tem
DHCP, então o UDPBD precisa de um IP fixo em `[red] ip`; o NULD mantém o IP do `bsd-udpbd.toml` do Neutrino igual a
ele. Enquanto o UDPBD ocupa o adaptador de rede, a rede do próprio launcher (capas, conquistas, atualizações) não fica
disponível.

## udpfs e o servidor da casa

Duas formas:

- **Com o catálogo do NULD** (`[juegos] servidor = <IP do servidor>`): os jogos são listados a partir do catálogo do
  servidor por HTTP, então aparecem na hora e mantêm capas, conquistas e ícones dos saves. Os memory cards virtuais
  deles ficam no servidor. Os aplicativos do servidor também são listados. Configuração:
  [Servidor da casa](Home-Server-pt).
- **Sem catálogo** (`servidor` vazio): qualquer servidor udpfs da rede (Server2PS2...) é montado como `udpfs:` e as
  pastas `DVD/` e `CD/` dele são listadas como qualquer outra origem. Precisa de um IP fixo em `[red] ip`, e não há
  capas nem conquistas pela rede.

Use cabo nas duas pontas: o udpfs não aguenta a perda de pacotes do WiFi. Desde a v1.2.13, um jogo num servidor udpfs
tenta encontrar o servidor de novo (por até cerca de um minuto) depois de perder a conexão; as notas da versão dizem
que isso ainda não foi testado num console.

## Discos, jogos de PS1 e aplicativos

Estes não são origens de `origen`; aparecem sempre:

- **O disco no leitor**: a primeira entrada. Discos de PS2 iniciam pela BIOS (`rom0:PS2LOGO`), discos de PS1 por
  `rom0:PS1DRV`.
- **Jogos de PS1**: arquivos `.VCD` do POPStarter em `mass0:/POPS/`, com `POPSTARTER.ELF` e `POPS_IOX.PAK` na mesma
  pasta. Só de uma USB.
- **Aplicativos**: `APPS/` no dispositivo de onde o NULD inicia, como um `.elf` solto ou uma pasta com `title.cfg`
  (`title=`, `boot=`). Os aplicativos da pasta `APPS/` do servidor da casa são baixados para `nuld/red.elf` e rodam de
  lá; só o ELF é baixado, então um aplicativo que lê outros arquivos da sua pasta ainda precisa estar na USB.

## Limites

- Até 1024 entradas.
- O Neutrino aceita cerca de 255 bytes de argumentos no total. Um caminho de ISO muito longo faz o início falhar com
  "Nome do ISO longo demais para o Neutrino: encurte-o".
- Um ISO sem serial no `SYSTEM.CNF` e sem o prefixo de nome no estilo do OPL (`SLUS_209.46.Title.iso`) é ignorado.
