# Updates

**English** · [Español](Updates-es) · [Português](Updates-pt)

Since v1.1 NULD updates itself over the network.

## For users

- With `[actualizaciones] buscar = si` (the default) and the network cable in, NULD checks for a newer release at
  boot. A notice says "NULD vX available: START to update".
- START opens the setup wizard with **Update NULD to vX** as its first row. X installs it and shows what was done per file; X again starts the new NULD.
- Every file is downloaded and checked against a manifest signed with the release key **before** anything is
  replaced. Only files that differ are downloaded. The swap is all or nothing, and the old files are kept as
  `<file>.old`.
- To turn it off: `[actualizaciones] buscar = no`.
- What happened is written to `launcher.txt` (`nuld update: ...`).

The update covers NULD's own files: `launcher.elf`, `neutrino/neutrino.elf`, `neutrino/modules/ee_core.elf`,
`neutrino/modules/raagent.irx` and `neutrino/modules/udpfs_fhi.irx`. The home server's files (`nuld_catalog.py`,
`nuld_hash`) are updated by hand ([Home server](Home-Server#updating-the-server)).

To update by hand instead, copy `launcher.elf` **and** `neutrino/` from the release zip over the ones on your drive.

## How it works

1. The launcher fetches `update.txt` and `update.sig` from
   `https://github.com/danielnuld/nuld/releases/latest/download/`, that is, from the latest **published** release.
2. `update.sig` is an ECDSA P-256 signature (DER, over SHA-256) of `update.txt`. The launcher verifies it against the
   public key built into it ([`src/update_sig.c`](https://github.com/danielnuld/nuld/blob/master/src/update_sig.c),
   the same key as [`tools/update-key.pub.pem`](https://github.com/danielnuld/nuld/blob/master/tools/update-key.pub.pem)).
   An unsigned or badly signed manifest is ignored.
3. If the manifest's version is newer than the running `NULD_VERSION`, the notice shows.
4. On install, each listed file is downloaded, checked for size and SHA-256, written as `<file>.new`, and only when
   every file is in, the old ones are renamed to `.old` and the new ones into place.

`update.txt` looks like this:

```
version = v1.3
file = launcher.elf launcher.elf <size> <sha256>
file = ee_core.elf neutrino/modules/ee_core.elf <size> <sha256>
...
```

It is written and signed by [`tools/make_update.py`](https://github.com/danielnuld/nuld/blob/master/tools/make_update.py);
the files are loose assets of the GitHub release next to the zip.

**Publishing a release reaches every console** that checks for updates. That is why CI only leaves a draft and a
person publishes it. See [Release process](Release-Process).

Code: [`src/selfupd.c`](https://github.com/danielnuld/nuld/blob/master/src/selfupd.c) (check and install),
[`src/update.c`](https://github.com/danielnuld/nuld/blob/master/src/update.c) (manifest parsing).

## A black screen after the loading screen (v1.2.8)

v1.2.8 could hang at boot when GitHub went quiet during the update check. Fixed in v1.2.11 (HTTPS reads give up after
8 seconds of silence). If you are stuck on v1.2.8: set `[actualizaciones] buscar = no` in `nuld/config.ini` on the
USB, boot, update by hand, then set it back.
