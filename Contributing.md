# Contributing

**English** · [Español](Contributing-es) · [Português](Contributing-pt)

Contributions are welcome: bug reports, fixes, themes, translations and features.

- Read [`CONTRIBUTING.md`](https://github.com/danielnuld/nuld/blob/master/CONTRIBUTING.md) and the
  [Code of Conduct](https://github.com/danielnuld/nuld/blob/master/CODE_OF_CONDUCT.md).
- Report bugs in the [issue tracker](https://github.com/danielnuld/nuld/issues) with your NULD version, console
  model, the game's source and the relevant lines of `launcher.txt`.

## Pull requests

- Open pull requests against `master`.
- They are merged with **squash**, so the PR title becomes the commit message: make it say what changed.
- All review conversations must be resolved before merging.
- CI must pass: `make test` on the host and the `launcher.elf` build in the ps2dev container
  ([`.github/workflows/build.yml`](https://github.com/danielnuld/nuld/blob/master/.github/workflows/build.yml)).
  PRs that touch the release path also run an unsigned packaging dry run.

## Before you open one

- Build it and run `make test` ([Building](Building), [Testing](Testing)).
- Test on a real PS2 when the change touches what the console does. PCSX2 is not the reference; say in the PR what
  you tested on and how.
- New on-screen text is written as `L("español", "English")` where it is used, and needs its Portuguese entry in
  `src/lang_pt.c` (`tools/lang_check.py`, part of `make test`, checks it).
- New `config.ini` keys go in the template in `src/config.c`, in all three languages, with a comment.
- Facts about hardware, the SDK or protocols go in
  [`docs/sources.md`](https://github.com/danielnuld/nuld/blob/master/docs/sources.md) with their source.

## Themes

A theme needs no code: see [Themes](Themes) and
[`docs/themes.md`](https://github.com/danielnuld/nuld/blob/master/docs/themes.md).

## License

NULD is GPL-3.0 (the launcher statically links wolfSSL, GPL-3.0+). The Neutrino fork in `third_party/neutrino-igr`
is AFL-3.0, as Neutrino.
