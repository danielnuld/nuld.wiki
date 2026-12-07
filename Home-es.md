# NULD

[English](Home) · **Español** · [Português](Home-pt)

NULD es un lanzador de juegos que corre en una PlayStation 2 real. Muestra tus juegos con sus portadas, los inicia
con [Neutrino](https://github.com/rickgaiser/neutrino) y suma lo que tiene el menú de una consola moderna: portadas
que descarga la propia consola, iconos 3D de las partidas guardadas, memory cards virtuales por juego, un menú dentro
del juego, juegos servidos desde un servidor de casa y RetroAchievements en hardware real. Su interfaz está en
español, inglés o portugués.

Se llamaba ORBIT hasta la v1.1. Al actualizar se conserva todo (consulta [Instalación](Installation-es#si-vienes-de-orbit)).

- **Sitio web, capturas y videos:** https://danielnuld.github.io/nuld/
- **Manual de usuario:** https://danielnuld.github.io/nuld/manual.html
- **Descarga:** [última versión](https://github.com/danielnuld/nuld/releases/latest)
- **Código fuente:** https://github.com/danielnuld/nuld (GPL-3.0; el fork de Neutrino es AFL-3.0)

## Funciones

- **Tres vistas** de tu biblioteca (carrusel, cuadrícula, lista) a 60 cuadros por segundo, con filtros (Todo, PS2,
  PS1, Apps) y una pantalla de carga animada.
- **Portadas descargadas por la PS2** por HTTPS desde [xlenore/ps2-covers](https://github.com/xlenore/ps2-covers)
  (las de PS1 desde xlenore/psx-covers), decodificadas y con tramado en la consola, y guardadas en la USB. También se
  leen las portadas de la carpeta `ART/` de OPL.
- **Iconos 3D de las partidas**: la partida más reciente de cada juego, leída de la memory card (o de su memory card
  virtual), girando en la ficha del juego.
- **Todos los orígenes que conoce Neutrino**: USB, disco duro interno (exFAT o HD Loader), MX4SIO, iLink, MMCE,
  UDPBD y un **servidor de juegos en casa** (udpfs + el servicio de catálogo de NULD) cuyos juegos aparecen al
  instante y conservan portadas, logros e iconos de partidas.
- **Memory cards virtuales**, una por juego (o una compartida), creadas la primera vez que juegas, en el mismo
  dispositivo del juego.
- **Opciones por juego** (triángulo): modo de video (nativo, 480p o 1080i), modos de compatibilidad, memory card.
- **Televisores CRT**: L2+R2 cambia el menú entre 720p y 480i (576i en consolas PAL), incluso sin ver la pantalla.
- **Menú dentro del juego**: mantén L1+L2+R1+R2+START+SELECT en un juego para pausarlo y reiniciar o apagar; además
  hay combinaciones directas para reiniciar y apagar (In Game Reset).
- **RetroAchievements en la consola** a través del cliente [xeRAbora](https://github.com/hacan359/xerabora) en tu red
  de casa, con un aviso de logro desbloqueado dentro del juego.
- **Discos, PS1 y aplicaciones**: inicia el disco de la unidad, juegos de PS1 con POPStarter y homebrew desde `APPS/`.
- **Asistente de configuración** en el primer arranque (START lo vuelve a abrir), que incluye instalar el arrancador
  de NULD en una memory card y configurar FreeMcBoot 1.966 para que lo inicie.
- **Actualización automática**: con el cable de red conectado, NULD encuentra una versión firmada más nueva y la
  instala con START.
- **Doce temas**, más los temas que cualquiera puede hacer con una carpeta que tenga un `theme.ini` y una imagen.

## Guía de usuario

- [Instalación](Installation-es): la USB, el primer arranque, el autoarranque de FreeMcBoot, si vienes de ORBIT
- [Configuración](Configuration-es): cada clave de `config.ini`, las opciones por juego, los botones
- [Orígenes de juegos](Game-Sources-es): USB, HDD, HD Loader, MMCE, MX4SIO, iLink, UDPBD, udpfs, discos, PS1, apps
- [Servidor de casa](Home-Server-es): udpfs + `nuld_catalog.py` en Linux
- [Portadas y arte](Covers-and-Art-es): descargas, `covers.py`, la carpeta `ART/` de OPL
- [Memory cards](Memory-Cards-es): virtuales por juego, compartidas y físicas; el arrancador
- [Logros](Achievements-es): RetroAchievements con el cliente xeRAbora
- [Temas](Themes-es): los temas incluidos y cómo hacer el tuyo
- [Menú dentro del juego](In-Game-Menu-es): combinaciones, reiniciar y apagar
- [Actualizaciones](Updates-es): cómo funciona la actualización automática
- [Solución de problemas](Troubleshooting-es): problemas comunes y el registro

## Desarrolladores

- [Building](Building)
- [Architecture](Architecture)
- [Testing](Testing)
- [Release process](Release-Process)
- [Contribuir](Contributing-es)

## Requisitos

- Una PS2 que pueda correr homebrew (FreeMcBoot o similar). Probado en una slim SCPH-75001.
- Una USB (FAT32; exFAT para ISOs de más de 4 GB), o en su lugar un MMCE (SD2PSX, MemCard PRO 2).
- Red (opcional): Ethernet integrada en los modelos slim, el adaptador de red en los fat. Por cable.
