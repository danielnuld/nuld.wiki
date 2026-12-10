# Configuración web

[English](Web-Config) · **Español** · [Português](Web-Config-pt)

Cambia los ajustes de NULD y las opciones de tus juegos desde un móvil o un PC, sin teclear con el mando. La PS2
sirve una pequeña página web mientras la necesitas.

## Cómo abrirla

1. Conecta el cable de red. La consola necesita una dirección IP (por DHCP o la fija de `[red]`).
2. Pulsa **START** para abrir el panel de configuración y ve a la pestaña **MÓVIL** con **L1 / R1**. La pestaña solo
   aparece cuando hay red.
3. Escanea el código QR, o escribe la dirección que se muestra (`http://<ip>/<código>`) en un navegador de un móvil o
   PC de la misma red.

La página funciona mientras la pestaña MÓVIL está abierta. Al cerrar la pestaña o el panel, o al iniciar un juego, el
servidor se apaga.

## Qué puedes cambiar

- **Ajustes**: todas las claves de [`config.ini`](Configuration-es), agrupadas como las pestañas del panel:
  - interruptores para sí / no;
  - listas para elegir un valor;
  - fichas para los orígenes de juegos y los botones del menú dentro del juego;
  - un deslizador para el volumen;
  - campos de texto para direcciones y servidores.

  La contraseña de Jellyfin nunca se envía al navegador: déjala vacía para conservarla, o escribe otra para cambiarla.
- **Juegos**: busca por título o serie, filtra por todos, favoritos, PS2, PS1 o apps, y toca la estrella para marcar
  un favorito. Toca un juego de PS2 para elegir su modo de video, memory card, modo de compatibilidad y modos de
  Neutrino: lo mismo que su panel △ en la tele.

Cada cambio se ve en la tele al momento y se guarda en la USB en menos de un segundo: `config.ini` para los ajustes y
`juegos.ini` para los juegos. Los ajustes que solo se leen al arrancar, como los orígenes de juegos y la red, lo
indican en la página. Se aplican la próxima vez que NULD arranca.

## Seguridad

- La dirección lleva un código de 4 letras, nuevo cada vez que abres la pestaña. Cualquier otra dirección de la
  consola responde "no encontrado", así que otros aparatos de tu red no pueden cambiar nada sin el código de tu tele.
- Solo funciona en tu red local, y solo mientras la pestaña está abierta.
- Las direcciones se comprueban antes de guardarse (`dhcp` o una IP válida), así que un error al escribir no puede
  dejar la consola sin red.

## Problemas comunes

- **No aparece la pestaña MÓVIL**: la consola no tiene red. Revisa el cable, y la IP en la pantalla de estado
  (SELECT).
- **"Sin conexión con la consola" en la página**: se cerró la pestaña MÓVIL. Ábrela de nuevo: el código cambia, así
  que escanea el QR nuevo.
- **La página no carga**: el móvil tiene que estar en la misma red que la PS2 (no en datos móviles ni en una Wi-Fi de
  invitados).
