# Contribuir

[English](Contributing) · **Español** · [Português](Contributing-pt)

Las contribuciones son bienvenidas: reportes de errores, correcciones, temas, traducciones y funciones.

- Lee [`CONTRIBUTING.md`](https://github.com/danielnuld/nuld/blob/master/CONTRIBUTING.es.md) y el
  [Código de Conducta](https://github.com/danielnuld/nuld/blob/master/CODE_OF_CONDUCT.es.md).
- Reporta los errores en el [gestor de issues](https://github.com/danielnuld/nuld/issues) con tu versión de NULD, el
  modelo de consola, el origen del juego y las líneas relevantes de `launcher.txt`.

## Pull requests

- Abre los pull requests contra `master`.
- Se fusionan con **squash**, así que el título del PR se convierte en el mensaje del commit: que diga qué cambió.
- Todas las conversaciones de la revisión tienen que estar resueltas antes de fusionar.
- La CI tiene que pasar: `make test` en el host y la compilación de `launcher.elf` en el contenedor de ps2dev
  ([`.github/workflows/build.yml`](https://github.com/danielnuld/nuld/blob/master/.github/workflows/build.yml)).
  Los PR que tocan el proceso de publicación también ejecutan un empaquetado de prueba sin firmar.

## Antes de abrir uno

- Compílalo y ejecuta `make test` ([Building](Building), [Testing](Testing)).
- Prueba en una PS2 real cuando el cambio toque lo que hace la consola. PCSX2 no es la referencia; di en el PR en qué
  lo probaste y cómo.
- El texto nuevo en pantalla se escribe como `L("español", "English")` donde se usa, y necesita su entrada en
  portugués en `src/lang_pt.c` (`tools/lang_check.py`, parte de `make test`, lo comprueba).
- Las claves nuevas de `config.ini` van en la plantilla de `src/config.c`, en los tres idiomas, con un comentario.
- Los datos sobre el hardware, el SDK o los protocolos van en
  [`docs/sources.md`](https://github.com/danielnuld/nuld/blob/master/docs/sources.md) con su fuente.

## Temas

Un tema no necesita código: consulta [Temas](Themes-es) y
[`docs/themes.md`](https://github.com/danielnuld/nuld/blob/master/docs/themes.es.md).

## Licencia

NULD es GPL-3.0 (el launcher enlaza estáticamente wolfSSL, GPL-3.0+). El fork de Neutrino en
`third_party/neutrino-igr` es AFL-3.0, como Neutrino.
