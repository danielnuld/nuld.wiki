# Logros

[English](Achievements) · **Español** · [Português](Achievements-pt)

NULD lleva [RetroAchievements](https://retroachievements.org/) a una PS2 real con la ayuda del cliente
[xeRAbora](https://github.com/hacan359/xerabora), que corre en una PC o servidor de tu red de casa y tiene la sesión
iniciada en tu cuenta de RetroAchievements.

## Configuración

1. En una PC o servidor de la misma red, ejecuta el cliente xeRAbora **v0.1.0-alpha.9** e inicia sesión. Es la
   versión con la que se prueba NULD: xeRAbora está en desarrollo activo y las versiones más nuevas pueden cambiar el
   protocolo. Descarga: https://github.com/hacan359/xerabora/releases/tag/v0.1.0-alpha.9
2. En la PS2, deja `[logros] activos = si` (el valor predeterminado) y conecta el cable de red.
3. Deja `[logros] servidor` vacío para buscar el cliente en la red, o pon su IP.

## Cómo funciona

- **Identificar**: cuando seleccionas un juego de PS2, NULD calcula su hash compatible con rcheevos (MD5 del nombre y
  los bytes del ejecutable de arranque, como `rc_hash_ps2` de rcheevos) y lo guarda en caché en
  `nuld/ra/<serial>.txt`. Los juegos del [servidor de casa](Home-Server-es) reciben el hash desde el catálogo.
- **Preguntar**: NULD le pregunta al cliente (UDP 18194) si el juego tiene un set. Los juegos que lo tienen muestran
  la etiqueta de logros y cuántos logros tiene.
- **Lista**: círculo abre la lista completa con los puntos y tu progreso, leída de la página del cliente (puerto
  18280). Arriba / abajo mueven, izquierda / derecha cambian de página, círculo o triángulo cierran.
- **Jugar**: presiona X cuando quieras; NULD no espera la respuesta. La pantalla de lanzamiento dice "Con logros", o
  "Sin logros: aún no había respuesta".
- **En el juego**: el launcher le pasa a Neutrino la lista de vigilancia del juego que le dio el cliente, y el fork de
  Neutrino de NULD carga un agente, `raagent.irx`, sobre la pila de red de Neutrino. En cada cuadro, la memoria
  vigilada del juego se copia al agente, que la envía al cliente; el cliente desbloquea los logros en tu perfil.
- **Aviso de desbloqueo**: cuando el cliente anuncia un desbloqueo, el juego se pausa unos 2.5 segundos bajo un
  recuadro con "LOGRO DESBLOQUEADO 5 PTS" (o el texto en inglés / portugués) y el título del logro. Los títulos salen
  de la lista del cliente al lanzar el juego (los que faltan por conseguir, hasta 128 por juego).

Avisos en la pantalla principal: "Logros: sin red" (sin cable o sin dirección), "Logros: sin servidor" (el cliente no
respondió: pon su IP en `[logros] servidor`).

## Qué no tiene logros

- Los juegos de HD Loader y el disco de la unidad (no hay un archivo ISO del que calcular el hash).
- Los juegos de PS1 y las aplicaciones.
- Los juegos iniciados con la build oficial de Neutrino en lugar del fork de NULD (NULD comprueba
  `neutrino/neutrino.elf`).

## Código

- [`src/achievements.c`](https://github.com/danielnuld/nuld/blob/master/src/achievements.c),
  [`src/achievements_io.c`](https://github.com/danielnuld/nuld/blob/master/src/achievements_io.c): hash, protocolo
  del cliente, lista de vigilancia.
- [`src/ra.c`](https://github.com/danielnuld/nuld/blob/master/src/ra.c): la integración con el launcher (worker,
  caché, lista).
- [`third_party/neutrino-igr/raagent`](https://github.com/danielnuld/nuld/tree/master/third_party/neutrino-igr/raagent):
  el agente del IOP; [`third_party/neutrino-igr/ra.c`](https://github.com/danielnuld/nuld/blob/master/third_party/neutrino-igr/ra.c):
  el lado de las capturas de memoria dentro del juego.
